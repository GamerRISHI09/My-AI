
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>My AI - Your Personal Assistant</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: Arial, sans-serif;
  background: #0b1020;
  color: white;
  min-height: 100vh;
  overflow: hidden;
}

.app {
  display: flex;
  height: 100vh;
}

/* Sidebar */
.sidebar {
  width: 250px;
  background: #10172a;
  padding: 22px;
  border-right: 1px solid #28314b;
}

.logo {
  font-size: 25px;
  font-weight: bold;
  background: linear-gradient(90deg,#60a5fa,#c084fc);
  background-clip: text;
  -webkit-text-fill-color: transparent;
}

.new-chat {
  width: 100%;
  padding: 13px;
  margin-top: 30px;
  border: 1px solid #485477;
  background: #1b2540;
  color: white;
  border-radius: 10px;
  cursor: pointer;
}

.new-chat:hover {
  background: #29395d;
}

/* Main */
.main {
  flex: 1;
  display: flex;
  flex-direction: column;
  background:
    radial-gradient(ellipse at top, #222a58 0%, transparent 50%),
    #0b1020;
}

.header {
  padding: 22px;
  border-bottom: 1px solid #28314b;
  font-size: 17px;
  font-weight: bold;
}

.messages {
  flex: 1;
  overflow-y: auto;
  padding: 30px 8%;
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.welcome {
  margin: auto;
  text-align: center;
}

.welcome h1 {
  font-size: clamp(30px, 5vw, 48px);
  background: linear-gradient(90deg,#60a5fa,#c084fc,#f0abfc);
  background-clip: text;
  -webkit-text-fill-color: transparent;
}

.welcome p {
  color: #aab5d0;
  margin-top: 12px;
}

.message {
  padding: 15px 18px;
  border-radius: 15px;
  max-width: 80%;
  line-height: 1.6;
  white-space: pre-wrap;
  overflow-wrap: anywhere;
}

.user {
  align-self: flex-end;
  background: linear-gradient(120deg,#4169e1,#8b5cf6);
}

.ai {
  align-self: flex-start;
  background: #1a2440;
  border: 1px solid #35415f;
}

/* Input */
.input-area {
  padding: 20px 8%;
}

.input-box {
  display: flex;
  gap: 10px;
  padding: 10px;
  background: #18213a;
  border: 1px solid #465476;
  border-radius: 16px;
}

input {
  flex: 1;
  min-width: 0;
  background: transparent;
  border: none;
  outline: none;
  color: white;
  padding: 12px;
  font-size: 15px;
}

input::placeholder {
  color: #8995b0;
}

.send {
  background: linear-gradient(120deg,#3b82f6,#9333ea);
  color: white;
  border: none;
  border-radius: 11px;
  padding: 0 20px;
  cursor: pointer;
  font-size: 16px;
}

.send:hover {
  opacity: 0.85;
}

.note {
  text-align: center;
  color: #75819b;
  font-size: 11px;
  margin-top: 12px;
}

@media(max-width:650px) {
  .sidebar { display: none; }
  .messages { padding: 22px 5%; }
  .input-area { padding: 14px 5%; }
}
</style>
</head>

<body>
<div class="app">

  <aside class="sidebar">
    <div class="logo">✦ My AI</div>
    <button class="new-chat" onclick="newChat()">
      + New Chat
    </button>
  </aside>

  <main class="main">

    <header class="header">
      ✦ My AI <span style="color:#9ca9c5;font-weight:normal"> / Assistant</span>
    </header>

    <section class="messages" id="messages">
      <div class="welcome" id="welcome">
        <h1>Welcome to My AI</h1>
        <p>Your personal AI assistant. Ask me anything!</p>
      </div>
    </section>

    <footer class="input-area">
      <div class="input-box">
        <input
          id="userInput"
          type="text"
          placeholder="Message My AI..."
          autocomplete="off"
        >
        <button class="send" onclick="sendMessage()">➤</button>
      </div>
      <div class="note">
        My AI is under development. AI connection coming next.
      </div>
    </footer>

  </main>
</div>

<script>
const input = document.getElementById("userInput");
const messages = document.getElementById("messages");

function addMessage(text, type) {
  const welcome = document.getElementById("welcome");
  if (welcome) welcome.remove();

  const div = document.createElement("div");
  div.className = "message " + type;
  div.textContent = text;
  messages.appendChild(div);

  messages.scrollTop = messages.scrollHeight;
}

function sendMessage() {
  const text = input.value.trim();
  if (!text) return;

  addMessage(text, "user");
  input.value = "";

  addMessage(
    "My AI's brain is not connected yet. We'll connect your Qwen model in the next step!",
    "ai"
  );
}

function newChat() {
  messages.innerHTML = `
    <div class="welcome" id="welcome">
      <h1>Welcome to My AI</h1>
      <p>Your personal AI assistant. Ask me anything!</p>
    </div>
  `;
  input.value = "";
}

input.addEventListener("keydown", function(event) {
  if (event.key === "Enter") sendMessage();
});
</script>

</body>
</html>

