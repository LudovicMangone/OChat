<script>
  import { pb } from "./lib/pb.js";
  import { onMount, tick } from "svelte"; // tick : attend que Svelte ait fini de mettre à jour le DOM après un changement de state
  import Markdown from "svelte-exmarkdown";

  // ---- API Mistral
  const apiUrl = "https://api.mistral.ai/v1/chat/completions";

  // ---- $ State
  let apiKeyDraft = $state(""); // Brouillon de l'input du user
  let apiKey = $state(""); // version finale du token que l'on envoie a mistral

  let userText = $state(""); // input de l'user
  let messages = $state([]); // [{ role, content, created }]
  let error = $state(""); // stock les messages d'erreur

  let isLoading = $state(false); // état "requête enc cours", désactive input/button et affiche "L'Ia écrit...""

  // ---- Conversations
  let conversations = $state([]); // liste PB
  let activeConversationsId = $state(""); // id de la conv active
  let newConversationTitle = $state("");

  // ---- Scroll
  let bottomRef; // référence DOM (bind:this)

  let userInputRef; 

  // -------------------------
  // Fonction pour le scroll
  // -------------------------
  async function scrollToBottom() {
    await tick(); // attendre que le DOM soit à jour
    bottomRef?.scrollIntoView({ behavior: "smooth" }); // permet de scroller vers le point de réf bottomRef
  }
  // -------------------------
  // Fonction pour changer le format de date
  // -------------------------
  function formatDateTime(isoString) {
    if (!isoString) return "";
    const d = new Date(isoString);
    return new Intl.DateTimeFormat("fr-FR", {
      dateStyle: "short", // date courte (ex: 16/01/26)
      timeStyle: "short", // heure courte (ex: 10:32)
    }).format(d);
  }

  // -------------------------
  // PocketBase : Conversations
  // -------------------------

  /**
   * loadConversations
   * -> récupère toutes les conversations depuis PB
   * -> triées par -updated (la + récemment modifiée en haut)
   * -> si aucune conversation active sélectionnée, on sélectionne la première*/
  async function loadConversations() {
    error = "";

    conversations = await pb
      .collection("conversations")
      .getFullList({ sort: "-updated" });
    // Si aucune active, on prend la première dispo
    if (!activeConversationsId && conversations.length > 0) {
      activeConversationsId = conversations[0].id;
    }
  }

  /**
   * createConversation
   * -> crée une nouvelle conversation dans PB
   * -> rafraîchit la sidebar (loadConversations)
   * -> met la nouvelle conversation en active
   * -> charge les messages (vide au début)
   */
  async function createConversation(e) {
    e.preventDefault();
    error = "";

    const title = newConversationTitle.trim();
    if (!title) {
      error = "Champs à remplir";
      return;
    }

    // Création dans PocketBase
    const created = await pb.collection("conversations").create({ title });

    newConversationTitle = "";

    // refresh sidebar + activer la nouvelle conv + charger ses messages
    await loadConversations();
    activeConversationsId = created.id;
    await loadMessages(activeConversationsId);
    
    await tick();
    userInputRef?.focus()
  }

  /**
   * selectConversation
   * -> appelée quand l’utilisateur clique sur une conversation
   * -> on met l’ID actif
   * -> on recharge les messages de cette conv
   */
  async function selectConversation(conversationId) {
    activeConversationsId = conversationId;
    await loadMessages(conversationId);
  }

  /**
   * deleteConversation
   * -> supprime une conversation ET ses messages
   *
   * - récupérer tous les messages de la conv
   * - delete chaque message
   * - delete la conversation
   *
   * Puis on refresh l’UI :
   * - reload conversations
   * - si une conversation existe encore => on affiche la 1ère
   * - sinon => messages=[] et active=""
   */
  async function deleteConversation(conversationId) {
    error = "";

    // 1) récupérer tous les messages de cette conversation
    const messagesToDelete = await pb.collection("messages").getFullList({
      filter: `conversation="${conversationId}"`,
    });

    // 2) supprimer chaque message
    for (const msg of messagesToDelete) {
      await pb.collection("messages").delete(msg.id);
    }

    // 3) supprimer la conversation
    await pb.collection("conversations").delete(conversationId);

    // 4) refresh sidebar
    await loadConversations();

    // 5) décider quoi afficher après suppression
    if (conversations.length > 0) {
      activeConversationsId = conversations[0].id;
      await loadMessages(activeConversationsId);
    } else {
      activeConversationsId = "";
      messages = [];
    }
  }

  // -------------------------
  // PocketBase : Messages
  // -------------------------

  /**
   * loadMessages(conversationId)
   * -> récupère les messages d’UNE conversation
   * -> triés par date "created" (chronologique)
   */
  async function loadMessages(conversationId) {
    error = "";

    // Si aucune conversation => UI vide
    if (!conversationId) {
      messages = [];
      return;
    }

    // Récupération via PocketBase
    const records = await pb.collection("messages").getFullList({
      sort: "created",
      filter: `conversation="${conversationId}"`,
    });

    // On transforme les records PocketBase en format UI simple
    messages = records.map((r) => ({
      role: r.role,
      content: r.content,
      created: r.created, // string ISO de PocketBase
    }));

    await scrollToBottom();
  }

  // -------------------------
  // Token (localStorage)
  // -------------------------

  /**
   * onMount :
   * -> au chargement, on cherche si un token existe en localStorage
   * -> si oui, on le met dans apiKey (ça débloque l’app)
   * -> puis on charge conversations + messages de la conversation active
   */
  onMount(async () => {
    const saved = localStorage.getItem("mistral_api_key");
    if (saved) {
      apiKey = saved;

      // Charger les conversations puis les messages de la conv active
      await loadConversations();
      await loadMessages(activeConversationsId);
    }
  });

  /**
   * saveToken
   * -> validation du token tapé
   * -> stock dans localStorage
   * -> copie dans apiKey (token final)
   * -> vide apiKeyDraft
   */
  function saveToken(e) {
    e.preventDefault();
    error = "";

    const t = apiKeyDraft.trim();
    if (!t) {
      error = "Tu dois saisir un token";
      return;
    }

    localStorage.setItem("mistral_api_key", t);
    apiKey = t;
    apiKeyDraft = "";
  }

  /**
   * removeToken
   * -> supprime le token du localStorage
   * -> reset toute l’app (state)
   */
  function removeToken() {
    localStorage.removeItem("mistral_api_key");
    apiKeyDraft = "";
    apiKey = "";

    conversations = [];
    activeConversationsId = "";
    messages = [];
    userText = "";
    error = "";
    isLoading = false;
  }

  // -------------------------
  // Mistral
  // -------------------------
  /**
   * callMistral
   * -> appelée au submit du form du chat
   *
   * Etapes :
   * 1) validation (token + prompt + conversation)
   * 2) UI : push message user dans messages
   * 3) PB : save message user
   * 4) payload : historique complet (messages[])
   * 5) fetch mistral
   * 6) UI : push réponse assistant
   * 7) PB : save réponse assistant
   */
  async function callMistral(e) {
    e.preventDefault();
    error = "";

    const token = apiKey.trim();
    const prompt = userText.trim();

    // validation
    if (!token || !prompt) {
      error = "Il faut un token et un message";
      return;
    }

    // obligatoire : une conversation active
    if (!activeConversationsId) {
      error =
        "Crée ou sélectionne une conversation avant d’envoyer un message.";
      return;
    }

    isLoading = true;

    // 1) PB : sauver message user
    const userRecord = await pb.collection("messages").create({
      role: "user",
      content: prompt,
      conversation: activeConversationsId,
    });

    // 2) UI : push message user
    messages.push({
      role: "user",
      content: prompt,
      created: userRecord.created, //la date de création
    });
    userText = "";
    await tick();
    userInputRef?.focus();
    await scrollToBottom();

    // 3) Payload : historique de la conversation active
    const payload = {
      model: "mistral-large-latest",
      messages: messages.map((m) => ({ role: m.role, content: m.content })),
    };

    try {
      // 4) fetch Mistral
      const response = await fetch(apiUrl, {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
          Accept: "application/json",
          Authorization: `Bearer ${token}`,
        },
        body: JSON.stringify(payload),
      });

      // gestion erreurs API
      if (!response.ok) {
        const txt = await response.text();
        error = `Erreur API (${response.status}) : ${txt}`;
        return;
      }

      // 5) parsing réponse JSON
      const data = await response.json();

      // extraction réponse assistant
      // ? = si valeur gauche existe alors continue sinon undefined
      // ?? = si à gauche = null ou undefined alors ""
      const assistantText = data.choices?.[0]?.message?.content ?? "";

      // 6) PB : sauvegarde réponse assistant
      const assistantRecord = await pb.collection("messages").create({
        role: "assistant",
        content: assistantText,
        conversation: activeConversationsId,
      });

      // 7) UI : push réponse assistant
      messages.push({
        role: "assistant",
        content: assistantText,
        created: assistantRecord.created, //la date de création
      });
      await scrollToBottom();
    } catch (error) {
      // erreur réseau (serveur down / offline / CORS / etc.)
      error = "Erreur réseau (impossible de contacter Mistral)";
    } finally {
      // quoi qu’il arrive (succès ou erreur), on coupe le loading
      isLoading = false;
      await tick()
      userInputRef?.focus();
    }
  }
</script>

<main>
  {#if !apiKey}
    <section class="token-screen">
      <h2>Renseigne ton token Mistral</h2>

      <form onsubmit={saveToken}>
        <input
          type="password"
          placeholder="Token Mistral"
          bind:value={apiKeyDraft}
        />
        <button type="submit">Valider</button>
      </form>

      {#if error}
        <p style="color:red">{error}</p>
      {/if}
    </section>
  {:else}
    <aside class="conversation">
      <h2>Conversations</h2>
      <ul class="conversation-list">
        {#each conversations as conversation}
          <li class="conversation-item">
            <button
              class="conversation-item-open"
              type="button"
              onclick={() => {
                activeConversationsId = conversation.id;
                loadMessages(conversation.id);
              }}
              disabled={isLoading}
              ><span class="conversation-item-name">{conversation.title}</span
              ></button
            >
            <button
              class="remove-button"
              type="button"
              aria-label="Supprime la conversation"
              onclick={() => deleteConversation(conversation.id)}>X</button
            >
          </li>
        {/each}
      </ul>
      <form class="new-conversation" onsubmit={createConversation}>
        <input
          type="text"
          placeholder="Nouvelle Conversation"
          class="new-conversation-area"
          bind:value={newConversationTitle}
        />
        <button type="submit" class="submit-button">Créer</button>
      </form>
      <div class="sidebar-footer">
    <button
      type="button"
      class="remove-token-button"
      onclick={removeToken}
    >
      🔐 Oublier le token
    </button>
  </div>
    </aside>
    <section class="chat">
      <div class="chat-scrolling-area">
        {#each messages as message}
          {#if message.role === "assistant"}
            <div class="message ia-message">
              <div class="bubble">
                <div class="markdown-body">
                  <Markdown md={message.content} />
                </div>
                <div class="message-date">
                  {formatDateTime(message.created)}
                </div>
              </div>
            </div>
          {:else}
            <div class="message user-message">
              <div class="bubble">
                <p>{message.content}</p>
                <div class="message-date">
                  {formatDateTime(message.created)}
                </div>
              </div>
            </div>
          {/if}
        {/each}
        {#if isLoading}
          <div class="typing-indicator">L'IA écrit...</div>
        {/if}
        <div bind:this={bottomRef}></div>
      </div>
      <form class="input-user-area" onsubmit={callMistral}>
        <input
          type="text"
          placeholder="Envoyer un message"
          class="user-input"
          bind:value={userText}
          bind:this={userInputRef}
          disabled={isLoading}
        />
        <button type="submit" class="send-button" disabled={isLoading}>
          {#if isLoading}Envoi en cours ...
          {:else}
            Envoyer
          {/if}
        </button>
      </form>
    </section>
  {/if}
  {#if error}
    <p style="color:red">{error}</p>
  {/if}
</main>

<style>
  main {
    width: 100%;
    color: var(--color-text);
    font-size: var(--text-size);
  }
  *,
  *::before,
  *::after {
    box-sizing: border-box;
  }
  aside {
    height: 50vh;
    width: 100%;
    background-color: var(--color-balance-dark);
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    overflow-y: auto;
    flex-grow: 1;
  }
  h2 {
    margin: 1rem;
  }

  ul {
    list-style: none;
    padding: 0.5rem 1rem;
    width: 100%;
    margin: 0;
    position: relative;
    overflow-y: auto;
    flex-grow: 1;
  }

  .conversation-list::-webkit-scrollbar {
    display: none;
  }
  .conversation-item {
    position: relative;
    width: 100%;
  }
  .conversation-item-open {
    border-radius: 4px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 1rem;
    margin-bottom: 1rem;
    background-color: var(--color-balance-medium);
    border: none;
    color: var(--color-text);
    text-align: left;
    width: 100%;
    cursor: pointer;
  }
  .conversation-item-open:hover {
    background-color: var(--color-balance-light);
    color: var(--color-balance-dark);
    transition: ease-in-out 0.3s;
  }
  .remove-button {
    position: absolute;
    border-radius: 4px;
    right: 1rem;
    background-color: var(--color-button);
    border: none;
    color: var(--color-text);
    cursor: pointer;
    z-index: 1;
    top: 20%;
    right: 0.5rem;
    padding: 0.5rem;
  }
  .remove-button:hover {
    background-color:rgba(255, 0, 0, 0.715) ;
    color: var(--color-balance-dark);
    transition: ease-in-out 0.3s;
  }
  .new-conversation {
    display: flex;
    flex-direction: column;
    border-radius: 4px;
    width: 100%;
    padding: 1rem;
    gap: 0.5rem;
  }
  .new-conversation-area {
    padding: 0.5rem;
    border: none;
    border-radius: 4px;
    width: 100%;
    margin-top: auto;
  }
  .submit-button {
    background-color: var(--color-button);
    border: none;
    color: var(--color-text);
    padding: 0.8rem;
    cursor: pointer;
  }
  .sidebar-footer {
  width: 100%;
  padding: 1rem;
  border-top: 1px solid rgba(0, 0, 0, 0.1);
}

.remove-token-button {
  width: 100%;
  padding: 0.6rem;
  font-size: 0.85rem;

  background: transparent;
  border: 1px solid var(--color-balance-dark);
  border-radius: 6px;

  color: var(--color-balance-light);
  cursor: pointer;
}

.remove-token-button:hover {
  background-color: rgba(255, 0, 0, 0.948);
}

  .chat {
    height: 50vh;
    width: 100%;
    background-color: var(--color-balance-light);
    display: flex;
    flex-direction: column;
    justify-content: space-between;
  }
  .chat-scrolling-area::-webkit-scrollbar {
    display: none;
  }
  .chat-scrolling-area {
    padding: 1rem;
    background-color: var(--color-balance-light);
    position: relative;
    overflow-y: auto;
    flex-grow: 1;
  }
  .message {
    margin-bottom: 1rem;
  }
  .ia-message {
    display: flex;
    justify-content: flex-start;
  }
  .user-message {
    display: flex;
    justify-content: flex-end;
  }
  .bubble {
    max-width: 70%;
    display: flex;
    flex-direction: column;
  }
  .message-date {
    font-size: 0.75rem;
    opacity: 0.7;
    margin-top: 0.25rem;
    padding: 0 0.5rem;
  }
  .typing-indicator {
    font-size: 0.85rem;
    color: #6c757d;
    margin-bottom: 1rem;
    font-style: italic;
  }
  .markdown-body {
    padding: 1rem;
    border-radius: 10px;
    background-color: var(--color-ia-message);
    color: var(--color-balance-dark);
  }
  .user-message .bubble p {
    margin: 0;
    padding: 1rem;
    border-radius: 10px;
    background-color: var(--color-balance-lighter);
    color: var(--color-balance-dark);
  }
  .message-date {
    font-size: 0.75rem;
    opacity: 1;
    margin-top: 0.25rem;
    padding: 0 0.25rem;
    color: var(--color-balance-dark);
  }
  .user-message {
    text-align: right;
    color: var(--color-balance-dark);
  }
  .input-user-area {
    display: flex;
    padding: 1rem;
    gap: 0.5rem;
    background-color: var(--color-balance-medium);
    border-radius: 1px;
  }
  .user-input {
    padding: 0.5rem;
    border: none;
    border-radius: 4px;
    width: 100%;
  }
  .send-button {
    background-color: var(--color-button);
    border: none;
    color: var(--color-text);
    padding: 0.8rem;
    cursor: pointer;
  }
  button,
  input {
    font: inherit;
  }

  @media (min-width: 900px) {
    main {
      display: flex;
      height: 100vh;
    }
    aside {
      width: 320px;
      height: 100vh;
    }
    .chat {
      width: 100%;
      height: 100vh;
    }
    .chat {
      min-width: 0;
    }
  }
</style>
