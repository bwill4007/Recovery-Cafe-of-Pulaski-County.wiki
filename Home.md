Welcome to the Recovery-Cafe-of-Pulaski-County wiki!const usernameInput = document.getElementById('username');
const messageInput = document.getElementById('message');
const sendButton = document.getElementById('send');
const messagesDiv = document.getElementById('chat-messages');

sendButton.addEventListener('click', () => {
    const username = usernameInput.value.trim() || 'Anonymous';
    const messageText = messageInput.value.trim();
    if (messageText) {
        addMessage(username, messageText);
        messageInput.value = '';
    }
});

function addMessage(username, message) {
    const messageDiv = document.createElement('div');
    messageDiv.classList.add('chat-message');
    messageDiv.innerHTML = `<strong>${username}:</strong> ${message}`;
    messagesDiv.appendChild(messageDiv);
    messagesDiv.scrollTop = messagesDiv.scrollHeight;
}