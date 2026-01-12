<script>
</script>

<main>
  <aside class="conversation">
    <h2>Conversations</h2>
    <ul class="conversation-list">
      <li class="conversation-item">
        <button class="conversation-item-open" type="button"><span class="conversation-item-name">Javascript</span></button>
        <button class="remove-button" type="button" aria-label="Supprime la conversation">X</button>
      </li>
      <li class="conversation-item">
        <button class="conversation-item-open" type="button"><span class="conversation-item-name">OSS 117 </span></button>
        <button class="remove-button" type="button" aria-label="Supprime la conversation">X</button>
      </li>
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
    </div>
    <form class="input-user-area">
      <input type="text" placeholder="Envoyer un message" class="user-input" />
      <button type="submit" class="send-button">Envoyer</button>
    </form>
  </section>
</main>

<style>
:root {
  --color-balance-dark: #343A40;
  --color-text:#F0EBE6;
  --color-button: #1779E4;
  --color-balance-light: #FFFFFF;
  --color-balance-medium: #494E53;
  --text-size: 16px
}
  main {
    width: 100%;
    color: var(--color-text);
  }
  aside {
    height: 50%;
    width: 100%;
    background-color: var(--color-balance-dark);
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    box-sizing: border-box;
  }
  h2 {
    margin: 1rem;
  }
  
  ul {
    list-style: none;
    padding: 0.5rem 1rem;
    box-sizing: border-box;
    width: 100%;
    margin: 0;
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
    font-size: var(--text-size);
    text-align: left;
    width: 100%;
    box-sizing: border-box;
    cursor: pointer;
  }
  .remove-button {
    position: absolute;
    border-radius: 4px;
    right: 1rem;
    background-color: var(--color-button);
    border: none;
    color: var(--color-text);
    font-size: var(--text-size);
    cursor: pointer;
    z-index: 1;
    top: 25%;
    right: 0.5rem;
  }
  .new-conversation {
    display: flex;
    flex-direction: column;
    border-radius: 4px;
    width: 100%;
    padding: 0.5rem;
    gap: 0.5rem;
    box-sizing: border-box;
  }
  .new-conversation-area {
    padding: 0.5rem;
    font-size: var(--text-size);
    border: none;
    border-radius: 4px;
    box-sizing: border-box;
    width: 100%;
  }


</style>
