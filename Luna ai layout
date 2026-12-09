
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>LUNA AI</title>

<style>
* { box-sizing: border-box; }

body {
  margin: 0;
  background: #101827;
  color: white;
  font-family: Arial, sans-serif;
}

header {
  padding: 20px;
  background: #182338;
  font-size: 25px;
  color: #b8a5ff;
  font-weight: bold;
}

main {
  max-width: 650px;
  margin: auto;
  padding: 20px;
}

h2 { margin-top: 35px; }

#chat {
  height: 55vh;
  overflow-y: auto;
  padding: 12px;
}

.message {
  padding: 13px;
  border-radius: 14px;
  margin: 12px 0;
  max-width: 85%;
  line-height: 1.5;
}

.user {
  background: #51428c;
  margin-left: auto;
}

.bot {
  background: #263449;
  margin-right: auto;
}

.controls {
  display: flex;
  gap: 8px;
}

input {
  flex: 1;
  min-width: 0;
  padding: 14px;
  border-radius: 12px;
  border: 1px solid #46536a;
  background: #202d42;
  color: white;
  font-size: 16px;
}

button {
  background: #8065dc;
  border: none;
  color: white;
  padding: 13px 17px;
  border-radius: 12px;
  font-size: 15px;
}

small { color: #aab8cd; }
</style>
</head>

<body>

<header>🌙 LUNA</header>

<main>
  <h2>Hello, I'm LUNA.</h2>
  <small>Your personal AI assistant.</small>

  <div id="chat" aria-live="polite">
    <div class="message bot">
      Hello! I'm LUNA. How can I help you?
    </div>
  </div>

  <div class="controls">
    <input id="input"
      placeholder="Message LUNA..."
      onkeydown="if(event.key==='Enter') sendMessage()">
    <button onclick="sendMessage()">Send</button>
  </div>
</main>

<script>
const chat = document.getElementById("chat");
const input = document.getElementById("input");

function addMessage(text, type) {
  const message = document.createElement("div");
  message.className = "message " + type;
  message.textContent = text;
  chat.appendChild(message);
  chat.scrollTop = chat.scrollHeight;
}

function lunaReply(text) {
  const command = text.toLowerCase().trim();

  if (command.includes("time")) {
    return "The current time is " +
      new Date().toLocaleTimeString();
  }

  if (command.includes("date") ||
      command.includes("today")) {
    return "Today's date is " +
      new Date().toLocaleDateString();
  }

  if (command.includes("hello") ||
      command.includes("hi")) {
    return "Hello! Nice to meet you. How can I help?";
  }

  if (command.includes("your name") ||
      command.includes("who are you")) {
    return "I'm LUNA, your personal AI assistant!";
  }

  if (command.includes("calculate")) {
    return "Calculator feature is coming soon!";
  }

  if (command.includes("weather")) {
    return "Live weather is coming soon!";
  }

  if (command.includes("bye")) {
    return "Goodbye! Have a wonderful day.";
  }

  return "I'm still learning. I don't understand that command yet.";
}

function sendMessage() {
  const text = input.value.trim();

  if (!text) return;

  addMessage(text, "user");

  const reply = lunaReply(text);

  setTimeout(() => {
    addMessage(reply, "bot");
  }, 300);

  input.value = "";
}
</script>

</body>
</html>
