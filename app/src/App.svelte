<script>
  import { pb } from "./lib/pb.js";
  import { onMount } from "svelte";
  import Markdown from "svelte-exmarkdown";
  import { tick } from "svelte";

  // liste des variables
  const apiUrl = "https://api.mistral.ai/v1/chat/completions";
  let apiKeyDraft = $state(""); // nous sert de brouillons pour enregistrer ce que tape le user
  let apiKey = $state(""); // version finale du token que l'on envoie a mistral
  let userText = $state("");
  let messages = $state([]);
  let error = $state("");
  let isLoading = $state(false); // variable boolean s'il on est dans une requete a mistral ou non
  let bottomRef; // création d'une ancre pour le scroll
  let conversations = $state([]); // on stock un tableau avec les conv
  let activeConversationsId = $state(""); // on stock l'ID de la conversation en cours
  let newConversationTitle = $state(""); // Variable pour stocker la nouvelle conversation

  // créer une conversation 
  async function createConversation(e) {   
    e.preventDefault();
    const title = newConversationTitle.trim();
    if (!title) {
      error = "Champs a remplir";
      return;
    }
    const created = await pb.collection("conversations").create({ title });
    newConversationTitle = "";
    await loadConversations();
    activeConversationsId = created.id;
    await loadMessages(created.id);
  }
  // charger conversation de pocketbase
  async function loadConversations() {
    error = "";
    conversations = await pb
      .collection("conversations")
      .getFullList({ sort: "-updated" });
    if (!activeConversationsId && conversations.length >= 1) {
      activeConversationsId = conversations[0].id;
    } else activeConversationsId = "";
  }

  // supprimer une conversation

  async function deleteConversation(conversationId){
    const messagesToDelete = await pb.collection("messages").getFullList({filter: `conversation="${conversationId}"`})
    for ( const message of messagesToDelete ){
      await pb.collection("messages").delete(message.id)}
      await pb.collection("conversations").delete(conversationId);
      await loadConversations()
      await loadMessages()  
      
    
    }
  // fonction pour charger l'historique de pocketbase
  async function loadMessages(conversationId) {
    error = ""; // vide la avriable error pour évité les vieux message d'erreur qu'il pourrait avoir
    const records = await pb
      .collection("messages")
      .getFullList({
        sort: "created",
        filter: `conversation="${conversationId}"`,
      }); // on stock dans record chaque item de la bdd .getfulllist trié par date de création qui se trouve dans pb (import plus de pocketbase).collection(notre collection pocketbase puis notre bdd "messages")
    messages = records.map((r) => {
      //on créer un tableau dans message avec la fonction map() fonctionne comme une boucle

      return {
        role: r.role, // on retourne donc le role
        content: r.content, // et le content
      };
    });
    scrollToBottom();
  }
  async function scrollToBottom() {
    // function permettant de scroller vers le bas de la conversation
    await tick(); // attend que Svelte ait fini de mettre à jour le DOM après un changement de state
    bottomRef?.scrollIntoView({ behavior: "smooth" }); // scroll jusqu'au repére bottomref s'il existe en scrollant de manière smooth
  }

  // fonction async pour gérer l'appel a mistral
  async function callMistral(e) {
    e.preventDefault(); // empeche le rafraichissement de la page
    error = "";

    const token = apiKey.trim(); // on stock la clé api avec .trim qui permet de ne pas prendre en compte les espace avant et après inutile
    const prompt = userText.trim(); // on stock ce que le user tape
    if (!token || !prompt) {
      // si l'un des deux vide alors met a jour error et l'on sort de la function
      error = "Il faut un token et un message";
      return;
    }
    if (!activeConversationsId) {
      error =
        "Crée ou sélectionne une conversation avant d’envoyer un message.";
      return;
    }
    isLoading = true; // bascule isLoading en true car les conditions sont remplis pour passer a la suite
    scrollToBottom(); // permet d'afficher l'IA écrit le temps que la réponse nous parvienne
    const payload = {
      // si ok on stock dans payload un objet qui contien le model IA et un tableau de messages que l'on enverra a mistral
      model: "mistral-large-latest",
      messages: [{ role: "user", content: prompt }],
    };
    messages.push({
      //on ajoute au tableau messages ligne 10 le "prompt" du user
      role: "user",
      content: prompt,
    });
    scrollToBottom(); //scroll lorsqu'on push le message du user
    payload.messages = messages; // on connecet le tableau messages de payload ligne 26 avec notre tableau ligne 10 pour que mistral dispose de l'historique
    try {
      // le try nous sert pour gérer les erreur type réseau ne focntione pas sans bloqué l'app
      await pb.collection("messages").create({
        // ajoute a notre bdd pocketbase l'input du user et await parce que l'on attends une réponse de pocketbase
        role: "user",
        content: prompt,
        conversation: activeConversationsId,
      });
      const response = await fetch(apiUrl, {
        // ici on fetch l'apiurl stcoker plus haut avec le bon endpoint
        method: "POST", //  la method post pour envoyer a l'api mistral
        headers: {
          "Content-Type": "application/json",
          Accept: "application/json",
          Authorization: `Bearer ${token}`, //ici on place le token pour vérif de la part de mistral
        },
        body: JSON.stringify(payload), // on convertit l'objet payload en text JSON poour envoie a mistral
      });
      if (!response.ok) {
        // si le if different response true alors on affiche erreur
        const txt = await response.text(); // on stock le text de response dans txt
        error = `Erreur API (${response.status}) : ${txt}`; // on stock dans error l'erreur avec la response status (code erreur) : response.text
        return; // et l'on sort de la function
      } // si response.ok === true alors on continue
      const data = await response.json(); //on stock dans data la response du fetch que l'on met .json
      messages.push({
        // et l'on push donc la réponse de mistral dans notre tableau messages
        role: "assistant", //on précise bien le role assistant pour bien différencier user et assistant
        content: data.choices[0].message.content, // on ajout la réponse de l'ia dans le content de notre tableau
      });
      scrollToBottom(); // scroll lorsque l'on push le message de l'ia
      await pb.collection("messages").create({
        // créer dans Pocketbase un ligne réponse de l'ia avec.create
        role: "assistant",
        content: data.choices[0].message.content,
        conversation: activeConversationsId,
      });
      userText = ""; // on renitialise la zone texte du user
    } catch (e) {
      // si le try echoue on arrive ici et on stock dans error une erreur qui ne peut etre que reseau
      error = "Erreur réseau (impossible de contacter Mistral)";
    } finally {
      isLoading = false; //pour qu'aorès le try la valeur de isLoading revient systematiquement a false
    }
  }

  onMount(async () => {
    // notre function au chargement de la page pour gérer le localstorage
    const saved = localStorage.getItem("mistral_api_key"); // on récupére la la clé api du localstorage
    if (saved) {
      apiKey = saved; // s'il y en une alors on la sotck dans apikey
      await loadConversations();
      await loadMessages(activeConversationsId);
    } // on lance la fonction au chargement de la page et si il y a une clé api ;
  });
  function saveToken() {
    // sauvegarde d'une clé api
    const t = apiKeyDraft.trim(); // on stock la clé que le user rentre
    if (!t) {
      // si vide alors on affiche message puis on sort de la function
      error = "tu dois saisir un token";
      return;
    }
    localStorage.setItem("mistral_api_key", t); // si ok alors on stock dans le localstorage la clé api
    apiKey = t;
    apiKeyDraft = "";
    error = ""; // et ici on rénitialise les const apikeydraft et error
  }
  function removeToken() {
    // ici function pour effacer la clé api
    localStorage.removeItem("mistral_api_key");
    apiKey = "";
    messages = [];
    userText = "";
    error = "";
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
    <button type="button" onclick={removeToken}> Oublier le token </button>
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
    </aside>
    <section class="chat">
      <div class="chat-scrolling-area">
        {#each messages as message}
          {#if message.role === "assistant"}
            <div class="message ia-message">
              <div class="markdown-body">
                <Markdown md={message.content} />
              </div>
            </div>
          {:else}
            <div class="message user-message">
              <p>{message.content}</p>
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
    color: var(--color-balance-dark);
    border-radius: 10px;
    margin-bottom: 1rem;
  }
  .user-message {
    background-color: var(--color-balance-lighter);
    display: flex;
    justify-content: end;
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
    max-width: 70%;
    background-color: var(--color-ia-message);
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
