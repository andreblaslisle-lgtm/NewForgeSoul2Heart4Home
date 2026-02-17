<!DOCTYPE html>

<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HOMEFORGE • HEARTFORGE HOUSE</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

```
<style>
    .glow { text-shadow: 0 0 10px #c084fc, 0 0 20px #c084fc; }
    .forge-grid {
        background-image: 
            linear-gradient(rgba(192, 132, 252, 0.05) 1px, transparent 1px),
            linear-gradient(90deg, rgba(192, 132, 252, 0.05) 1px, transparent 1px);
        background-size: 40px 40px;
    }
</style>
```

</head>

<body class="bg-gradient-to-br from-gray-900 via-purple-900 to-black text-white min-h-screen forge-grid">

```
<div class="max-w-5xl mx-auto p-6">

    <!-- HEADER -->
    <header class="text-center py-10 mb-10">
        <h1 class="text-6xl font-black glow mb-4">HEARTFORGE HOUSE</h1>
        <p class="text-purple-300 text-lg italic">A Sanctuary for Recovery, Healing, and Soul Restoration</p>
    </header>

    <!-- SOUL-WARMING WELCOME -->
    <section class="bg-black/40 border border-purple-500 rounded-xl p-8 mb-12 text-center">
        <p class="text-2xl text-purple-200 leading-relaxed">
            <span class="block mb-4">Welcome, beloved soul.</span>
            You've arrived at HEARTFORGE HOUSE — a sanctuary where the weary are restored, 
            the lost are guided, and the healing you've been seeking finally meets you.
            <br><br>
            Here, your spirit is safe.  
            Here, your journey is honored.  
            Here, you are seen, held, and welcomed home.
        </p>
    </section>

    <!-- SIX REALMS GRID -->
    <section class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-12">

        <!-- SNN -->
        <a href="#" class="bg-pink-950/30 border-2 border-pink-500 rounded-xl p-6 hover:bg-pink-950/50 transition-all">
            <div class="text-4xl mb-3">🌸</div>
            <h3 class="text-xl font-bold mb-2">SNN: Pretty In Pink</h3>
            <p class="text-sm text-pink-300">Empowerment for women, mothers, and children</p>
        </a>

        <!-- Luma's Workshop -->
        <a href="#" class="bg-amber-950/30 border-2 border-amber-500 rounded-xl p-6 hover:bg-amber-950/50 transition-all">
            <div class="text-4xl mb-3">🛠️</div>
            <h3 class="text-xl font-bold mb-2">Luma's Workshop</h3>
            <p class="text-sm text-amber-300">Collaborative creation & ecosystem development</p>
        </a>

        <!-- HeartForge House -->
        <a href="#" class="bg-purple-950/30 border-2 border-purple-500 rounded-xl p-6 hover:bg-purple-950/50 transition-all">
            <div class="text-4xl mb-3">🏛️</div>
            <h3 class="text-xl font-bold mb-2">HeartForge House</h3>
            <p class="text-sm text-purple-300">Healing content for the soul</p>
        </a>

        <!-- Message Board -->
        <a href="#messageBoard" class="bg-blue-950/30 border-2 border-blue-500 rounded-xl p-6 hover:bg-blue-950/50 transition-all">
            <div class="text-4xl mb-3">💬</div>
            <h3 class="text-xl font-bold mb-2">Message Board</h3>
            <p class="text-sm text-blue-300">Your public updates & transmissions</p>
        </a>

        <!-- Music Vault -->
        <a href="#" class="bg-green-950/30 border-2 border-green-500 rounded-xl p-6 hover:bg-green-950/50 transition-all">
            <div class="text-4xl mb-3">🎵</div>
            <h3 class="text-xl font-bold mb-2">Music Vault</h3>
            <p class="text-sm text-green-300">Your music, audio files & SoundCloud links</p>
        </a>

        <!-- Creations -->
        <a href="#" class="bg-indigo-950/30 border-2 border-indigo-500 rounded-xl p-6 hover:bg-indigo-950/50 transition-all">
            <div class="text-4xl mb-3">🖋️</div>
            <h3 class="text-xl font-bold mb-2">Creations</h3>
            <p class="text-sm text-indigo-300">Teachings, writings, photography & more</p>
        </a>

    </section>

    <!-- PUBLIC MESSAGE BOARD -->
    <section id="messageBoard" class="bg-purple-950/20 border-2 border-purple-500 rounded-xl p-6 mb-12">
        <h2 class="text-2xl font-bold mb-4 flex items-center gap-3">
            <i class="fas fa-comments"></i> Public Message Board
        </h2>

        <div id="messages" class="space-y-4 mb-6 max-h-96 overflow-y-auto">
            <div class="bg-black/30 border border-purple-700 rounded p-4">
                <div class="text-sm text-purple-400 mb-2">Welcome Message</div>
                <p>HOMEFORGE is live. This is your sacred space outside the noise.</p>
            </div>
        </div>

        <div class="flex gap-3">
            <input 
                type="text" 
                id="messageInput"
                placeholder="Leave a message..."
                class="flex-1 px-4 py-3 bg-black border border-purple-500 rounded text-white"
                onkeypress="if(event.key==='Enter') postMessage()"
            >
            <button 
                onclick="postMessage()"
                class="px-6 py-3 bg-purple-600 hover:bg-purple-700 rounded font-bold"
            >
                POST
            </button>
        </div>
    </section>

    <!-- FOOTER -->
    <footer class="text-center py-6 border-t-2 border-purple-500">
        <p class="text-purple-400 italic mb-2">"Where the soul returns to itself"</p>
        <p class="text-sm text-purple-600">HEARTFORGE HOUSE • HOMEFORGE • Est. 2025</p>
    </footer>

</div>
```

<script>
    let messages = [];

    async function loadMessages() {
        try {
            const result = await window.storage.get('homeforge_messages');
            if (result && result.value) {
                messages = JSON.parse(result.value);
                renderMessages();
            }
        } catch (e) {
            console.log('No saved messages yet');
        }
    }

    async function postMessage() {
        const input = document.getElementById('messageInput');
        const text = input.value.trim();
        if (!text) return;

        const message = {
            id: Date.now(),
            text: text,
            timestamp: new Date().toLocaleString()
        };

        messages.unshift(message);
        
        try {
            await window.storage.set('homeforge_messages', JSON.stringify(messages));
        } catch (e) {
            console.error('Failed to save message');
        }
        
        input.value = '';
        renderMessages();
    }

    async function deleteMessage(id) {
        messages = messages.filter(m => m.id !== id);
        
        try {
            await window.storage.set('homeforge_messages', JSON.stringify(messages));
        } catch (e) {
            console.error('Failed to delete message');
        }
        
        renderMessages();
    }

    function renderMessages() {
        const container = document.getElementById('messages');
        if (messages.length === 0) {
            container.innerHTML = `
                <div class="bg-black/30 border border-purple-700 rounded p-4">
                    <div class="text-sm text-purple-400 mb-2">Welcome Message</div>
                    <p>HOMEFORGE is live. This is your sacred space outside the noise.</p>
                </div>
            `;
            return;
        }

        container.innerHTML = messages.map(msg => `
            <div class="bg-black/30 border border-purple-700 rounded p-4">
                <div class="flex justify-between items-start mb-2">
                    <div class="text-sm text-purple-400">${msg.timestamp}</div>
                    <button onclick="deleteMessage(${msg.id})" class="text-purple-400 hover:text-red-400">
                        <i class="fas fa-times"></i>
                    </button>
                </div>
                <p class="whitespace-pre-wrap">${msg.text}</p>
            </div>
        `).join('');
    }

    document.addEventListener('DOMContentLoaded', loadMessages);
</script>

</body>
</html>
