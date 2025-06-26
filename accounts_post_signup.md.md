<html><body>
<!--StartFragment--><html><head></head><body><p>Perfekt! Um das gewünschte Ziel zu erreichen – <strong>per Klick auf „Copy“ eine saubere <code>.md</code>-Datei erhalten</strong> – hast du zwei einfache Möglichkeiten, je nach Plattform:</p>
<hr>
<h2>✅ <strong>Möglichkeit A: Lokale <code>.md</code>-Datei sofort nutzbar (Copy + Save)</strong></h2>
<p>Hier ist der <strong>komplette Inhalt als reines Markdown</strong>. Du kannst einfach auf „Copy“ klicken (oben rechts bei diesem Block – oder per Strg + A → Strg + C) und die Datei lokal als <code>accounts_post_signin.md</code> abspeichern:</p>
<h3>📦 Datei: <code>accounts_post_signin.md</code></h3>
<pre><code class="language-md"># 🔐 POST `/accounts/signin`

## 🧩 Funktion  
Authentifiziert einen Benutzer basierend auf E-Mail und Passwort und liefert bei Erfolg ein JWT-Token zurück, das für spätere Anfragen benötigt wird.

## 🔐 Authentifizierung  
❌ **Nicht erforderlich für diesen Aufruf**  
✅ **Ergebnis dieses Calls ist ein Token für geschützte Endpunkte**

## 📥 Request Body: `AccountSignInDTO`

```json
{
  "email": "user@example.com",
  "password": "geheimespasswort"
}
</code></pre>
<hr>
<h2>📤 Response: <code>200 OK</code></h2>
<pre><code class="language-json">{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "id": 1,
  "username": "myuser",
  "email": "user@example.com",
  "role": "APPRENTICE"
}
</code></pre>
<hr>
<h2>⚠️ Fehlerfälle</h2>

Status | Beschreibung
-- | --
400 | Validierungsfehler (z. B. ungültige Struktur)
401 | Falsche E-Mail oder Passwort oder Account deaktiviert


<hr>
<h2>🧠 Logik (aus <code>AccountController#signIn</code>)</h2>
<ul>
<li>
<p>Benutzer wird anhand von E-Mail &amp; Passwort via <code>AuthenticationManager</code> authentifiziert.</p>
</li>
<li>
<p>Bei Erfolg wird ein <code>Account</code>-Objekt zurückgegeben und in den <code>SecurityContext</code> gesetzt.</p>
</li>
<li>
<p>Anschließend wird mit <code>accountService.generateToken(account)</code> ein JWT erstellt.</p>
</li>
<li>
<p>Die Antwort enthält neben dem Token auch Account-Informationen als DTO (<code>TokenResponseDTO</code>).</p>
</li>
</ul>
<hr>
<h2>🔄 Folgeaktionen</h2>
<p>Das erhaltene Token muss bei allen geschützten Endpunkten im Header mitgesendet werden:</p>
<pre><code>Authorization: Bearer &lt;token&gt;
</code></pre>
<pre><code>
---