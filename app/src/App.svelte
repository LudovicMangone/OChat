<script>
  let conversations = [
    { id: 1, title: 'Javascript', message:[] },
    { id: 2, title: 'OSS 117', message:[] }
  ];

  let activeConversationId = 1;

  function selectConversation(id){
    activeConversationId = id;
  }
</script>

<main>
  <aside class="conversation">
    <h2>Conversations</h2>
    <!--<p>{activeConversationId}</p>-->
    <ul class="conversation-list">
      {#each conversations as conversation}
      <li class="conversation-item">
        <button class="conversation-item-open" type="button" onclick={() => selectConversation(conversation.id)}><span class="conversation-item-name">{conversation.title}</span></button>
        <button class="remove-button" type="button" aria-label="Supprime la conversation">X</button>
      </li>
{/each}
    </ul>
    <form class="new-conversation">
      <input
        type="text"
        placeholder="Nouvelle Conversation"
        class="new-conversation-area"
      />
      <button type="submit" class="submit-button">Créer</button>
    </form>
  </aside>
  <section class="chat">
    <div class="chat-scrolling-area">
      <div class="message ia-message">
        <p>Bonjour, comment puis-je vous aider aujourd'hui ?</p>
      </div>
      <div class="message user-message">
        <p>Peux-tu m'aider à écrire du code en Svelte ?</p>
      </div>
      <div class="message ia-message">
        <p>Bien sûr ! Que souhaitez-vous savoir sur Svelte ?</p>
      </div>
      <div class="message ia-message">
        <p>Bien sûr ! Que souhaitez-vous savoir sur Svelte ?</p>
      </div>
    </div>
    <form class="input-user-area">
      <input type="text" placeholder="Envoyer un message" class="user-input" />
      <button type="submit" class="send-button">Envoyer</button>
    </form>
  </section>
</main>

<style>
  

  main {
    width: 100%;
    color: var(--color-text);
    font-size: var(--text-size);
  }
  *, *::before, *::after { box-sizing: border-box; }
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
    position:relative;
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
    border : none;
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
    padding : 1rem;
    background-color: var(--color-balance-light);
    position:relative;
    overflow-y: auto;
    flex-grow: 1;
  }
  .message {
    color:var(--color-balance-dark);
    border-radius: 10px;
    padding: 1rem;
    margin-bottom: 1rem;
  }
  .user-message {
    background-color: var(--color-balance-lighter);
    display: flex;
    justify-content: end;
  }
  .ia-message {
    background-color: var(--color-ia-message);
    display: flex;
    flex-direction: row;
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
    border : none;
    color: var(--color-text);
    padding: 0.8rem;
    cursor: pointer;
  }
  button, input { font: inherit; }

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
