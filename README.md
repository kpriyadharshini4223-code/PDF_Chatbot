
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>PDF AI Chatbot</title>
  <link rel="stylesheet" href="style.css">

  <!-- PDF Reader Library -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
</head>
<body>

<div class="app">

  <aside class="sidebar">
    <div class="logo">✦ PDF AI</div>

    <button class="new-chat" onclick="clearChat()">
      + New Chat
    </button>

    <div class="side-title">DOCUMENT</div>

    <label class="upload-box" for="pdfFile">
      <span>📄</span>
      <b>Upload PDF</b>
      <small>Click to select PDF</small>
    </label>

    <input type="file" id="pdfFile" accept=".pdf">

    <div id="fileStatus" class="file-status">
      No PDF uploaded
    </div>

    <div class="side-title">SETTINGS</div>

    <button class="side-btn" onclick="toggleTheme()">
      🌙 Toggle Dark Mode
    </button>

    <button class="side-btn" onclick="exportChat()">
      📥 Export Chat JSON
    </button>

    <button class="side-btn" onclick="clearChat()">
      🗑 Clear Chat
    </button>

    <div class="sidebar-bottom">
      <span>⚡ PDF AI Assistant</span>
      <small>No API Key Required</small>
    </div>
  </aside>

  <main class="main">

    <header class="topbar">
      <div>
        <h2>PDF Assistant</h2>
        <p>Ask anything about your PDF document</p>
      </div>
      <div class="status">
        <span class="dot"></span> Online
      </div>
    </header>

    <section class="chat-area" id="chatArea">

      <div class="welcome" id="welcome">
        <div class="welcome-icon">✦</div>
        <h1>How can I help you?</h1>
        <p>Upload your PDF and ask questions about it.</p>

        <div class="suggestions">
          <button onclick="suggestQuestion('Summarize this PDF')">
            📚 Summarize PDF
          </button>

          <button onclick="suggestQuestion('What are the main topics?')">
            💡 Main Topics
          </button>

          <button onclick="suggestQuestion('Explain this document simply')">
            🧠 Explain Simply
          </button>

          <button onclick="suggestQuestion('Give me important questions')">
            ❓ Important Questions
          </button>
        </div>
      </div>

      <div id="messages"></div>

    </section>

    <div class="bottom-area">

      <div class="document-info" id="documentInfo">
        📄 Upload a PDF to get started
      </div>

      <div class="input-box">
        <textarea
          id="userInput"
          placeholder="Ask a question about your PDF..."
          rows="1"
          onkeydown="handleKey(event)"
        ></textarea>

        <button id="sendBtn" onclick="sendMessage()">
          ➤
        </button>
      </div>

      <div class="input-footer">
        <span>PDF-based answers • No API required</span>
        <span>Press Enter to send</span>
      </div>

    </div>

  </main>

</div>

<script src="script.js"></script>
</body>
</html>
