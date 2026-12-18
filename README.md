# Bot Community SAMP by Rajell

[English](#english) | [Bahasa Indonesia](#bahasa-indonesia)

---

## English

A Discord bot (Node.js + discord.js v14) for a SA-MP community. It handles member registration through a PC/Android ticket form, promote/demote logs, a blacklist log, a message builder, and bot status monitoring. All messages use Discord **Components V2** containers.

### Features

| Command / Feature | Who can use it | What it does |
|---|---|---|
| `/panelticket` | Members with `ADMIN_ROLE_ID` | Posts the registration panel: banner, trial rules, and the **PC/Laptop** and **Android** buttons |
| Registration form | Anyone (via the panel buttons) | Opens a modal (name, origin, age, reason, gameplay link) and posts it to the PC or Android thread, mentioning `PENGURUS_ROLE_ID` and the applicant |
| `/logsmember` | Administrator | Promotes (adds a role) or demotes (removes a role) a member and writes a log to `ChannelLogMembers` |
| `/blacklist` | Administrator | Writes a blacklist record (staff, member, Discord ID, reason) to `ChannelLogBlacklist` |
| `/embed create` / `/embed edit` | Manage Messages | Creates or edits a Components V2 container (title size, title, body, optional image). Only messages sent by this bot can be edited |
| `/uptime` | Everyone | Shows how long the bot has been online |
| Status monitor | Automatic | Posts online/offline status and error reports to the configured channels |

> `/blacklist` only **records** the blacklist in the log channel. It does not ban, kick or change roles.

### Requirements

- Node.js 18 or newer
- A Discord application with a bot token ([Discord Developer Portal](https://discord.com/developers/applications))
- **Message Content Intent** enabled in the Developer Portal (the bot requests it at startup, and login fails with a "disallowed intents" error if it is off)
- Bot permissions in your server: View Channel, Send Messages, and **Manage Roles** (for `/logsmember`). The bot's role must sit above the roles it assigns

### Installation

```bash
git clone https://github.com/Jellxyzzz/Bot-Community-By-Rajell.git
cd Bot-Community-By-Rajell
npm install
cp config.json.example config.json
# edit config.json (see the table below)
node index.js
```

Slash commands are registered automatically every time the bot starts. You can also register them manually with `node deploy-commands.js`.

### Configuration (`config.json`)

| Key | Meaning |
|---|---|
| `token` | Bot token |
| `clientId` | Application (bot) ID |
| `statusChannelId` | Channel for the "Bot Online" message and uncaught exception reports |
| `logChannelId` | Channel for "Bot Offline" messages and unhandled rejection reports. **Not in `config.json.example`, add it yourself** |
| `ADMIN_ROLE_ID` | Role allowed to run `/panelticket` |
| `PENGURUS_ROLE_ID` | Role mentioned when a new registration form is submitted |
| `ChannelLogMembers` | Log channel for `/logsmember` |
| `ChannelLogBlacklist` | Log channel for `/blacklist` |
| `ThreadPcId` | Thread where PC registration forms are posted |
| `ThreadAndroId` | Thread where Android registration forms are posted |
| `ChannelLogTicketId` | Log channel that records each new registration |
| `ChannelArchivedRegister` | Not used by the current code |
| `developerIds` | Not used by the current code |

Example:

```json
{
  "token": "YOUR_BOT_TOKEN",
  "clientId": "YOUR_APPLICATION_ID",
  "statusChannelId": "123456789012345678",
  "logChannelId": "123456789012345678",
  "ADMIN_ROLE_ID": "123456789012345678",
  "PENGURUS_ROLE_ID": "123456789012345678",
  "ChannelLogMembers": "123456789012345678",
  "ChannelLogBlacklist": "123456789012345678",
  "ThreadPcId": "123456789012345678",
  "ThreadAndroId": "123456789012345678",
  "ChannelLogTicketId": "123456789012345678"
}
```

### Customizing

Some content is written directly in the source and must be edited for your own community:

- `commands/admin/panelticket.js`: banner image URLs, the trial rules text, the channel link in the registration guide, and the user mentioned in the "Attention" section.
- `commands/admin/logsmeber.js` and `commands/admin/blacklist.js`: the banner image URL (`imageUrl`).
- `events/ticketHandlerr.js`: the modal title and form fields.
- `index.js`: the bot's rotating "Watching" status text.

### Project structure

```
index.js                 Entry point: loads commands and events, logs in
deploy-commands.js       Manual slash command registration
config.json.example      Configuration template
commands/admin/          embed, logsmember, blacklist, panelticket
commands/tools/          uptime
events/                  Registration button and modal handler
utils/                   Status monitor and error monitoring
```

### Security

- **Never commit `config.json`.** It contains your bot token. Add it to `.gitignore`. If a token is ever exposed, reset it in the Developer Portal right away.
- Registration forms contain personal details (name, age). Keep the target threads private to staff.

### Credits

Made by **Rajell**. Questions: [Discord (House Rajell)](https://discord.gg/gNwc47m3QP) | [YouTube](https://youtube.com/@Rajell)

---

## Bahasa Indonesia

Bot Discord (Node.js + discord.js v14) untuk komunitas SA-MP. Fiturnya mencakup pendaftaran member lewat form ticket PC/Android, log promote/demote, log blacklist, pembuat pesan (embed), dan monitoring status bot. Semua pesan memakai container **Components V2** Discord.

### Fitur

| Command / Fitur | Siapa yang bisa | Fungsi |
|---|---|---|
| `/panelticket` | Member dengan `ADMIN_ROLE_ID` | Memasang panel pendaftaran: banner, aturan trial, dan tombol **PC/Laptop** serta **Android** |
| Form pendaftaran | Siapa saja (lewat tombol panel) | Membuka modal (nama, asal, umur, alasan, link gameplay) lalu mengirimnya ke thread PC atau Android, dengan mention `PENGURUS_ROLE_ID` dan pendaftar |
| `/logsmember` | Administrator | Promote (beri role) atau demote (cabut role) member dan menulis log ke `ChannelLogMembers` |
| `/blacklist` | Administrator | Mencatat blacklist (staff, member, Discord ID, alasan) ke `ChannelLogBlacklist` |
| `/embed create` / `/embed edit` | Manage Messages | Membuat atau mengedit container Components V2 (ukuran judul, judul, isi, gambar opsional). Hanya pesan milik bot ini yang bisa diedit |
| `/uptime` | Semua orang | Menampilkan sudah berapa lama bot online |
| Status monitor | Otomatis | Mengirim status online/offline dan laporan error ke channel yang diatur |

> `/blacklist` hanya **mencatat** blacklist di channel log. Command ini tidak melakukan ban, kick, atau mengubah role.

### Kebutuhan

- Node.js 18 atau lebih baru
- Aplikasi Discord dengan token bot ([Discord Developer Portal](https://discord.com/developers/applications))
- **Message Content Intent** aktif di Developer Portal (bot memintanya saat start, dan login gagal dengan error "disallowed intents" jika dimatikan)
- Izin bot di server: View Channel, Send Messages, dan **Manage Roles** (untuk `/logsmember`). Role bot harus berada di atas role yang diberikannya

### Instalasi

```bash
git clone https://github.com/Jellxyzzz/Bot-Community-By-Rajell.git
cd Bot-Community-By-Rajell
npm install
cp config.json.example config.json
# edit config.json (lihat tabel di bawah)
node index.js
```

Slash command didaftarkan otomatis setiap bot dijalankan. Kamu juga bisa mendaftarkannya manual dengan `node deploy-commands.js`.

### Konfigurasi (`config.json`)

| Key | Arti |
|---|---|
| `token` | Token bot |
| `clientId` | Application (bot) ID |
| `statusChannelId` | Channel untuk pesan "Bot Online" dan laporan uncaught exception |
| `logChannelId` | Channel untuk pesan "Bot Offline" dan laporan unhandled rejection. **Tidak ada di `config.json.example`, tambahkan sendiri** |
| `ADMIN_ROLE_ID` | Role yang boleh menjalankan `/panelticket` |
| `PENGURUS_ROLE_ID` | Role yang di-mention saat ada form pendaftaran baru |
| `ChannelLogMembers` | Channel log untuk `/logsmember` |
| `ChannelLogBlacklist` | Channel log untuk `/blacklist` |
| `ThreadPcId` | Thread tujuan form pendaftaran PC |
| `ThreadAndroId` | Thread tujuan form pendaftaran Android |
| `ChannelLogTicketId` | Channel log yang mencatat setiap pendaftaran baru |
| `ChannelArchivedRegister` | Tidak dipakai oleh kode saat ini |
| `developerIds` | Tidak dipakai oleh kode saat ini |

Contoh:

```json
{
  "token": "TOKEN_BOT_KAMU",
  "clientId": "APPLICATION_ID_KAMU",
  "statusChannelId": "123456789012345678",
  "logChannelId": "123456789012345678",
  "ADMIN_ROLE_ID": "123456789012345678",
  "PENGURUS_ROLE_ID": "123456789012345678",
  "ChannelLogMembers": "123456789012345678",
  "ChannelLogBlacklist": "123456789012345678",
  "ThreadPcId": "123456789012345678",
  "ThreadAndroId": "123456789012345678",
  "ChannelLogTicketId": "123456789012345678"
}
```

### Kustomisasi

Sebagian isi ditulis langsung di kode sumber dan perlu kamu ubah sesuai komunitasmu:

- `commands/admin/panelticket.js`: URL gambar banner, teks aturan trial, link channel di panduan pendaftaran, dan user yang di-mention di bagian "Attention".
- `commands/admin/logsmeber.js` dan `commands/admin/blacklist.js`: URL gambar banner (`imageUrl`).
- `events/ticketHandlerr.js`: judul modal dan kolom form.
- `index.js`: teks status "Watching" yang berganti-ganti.

### Struktur proyek

```
index.js                 Titik masuk: memuat command dan event, lalu login
deploy-commands.js       Pendaftaran slash command manual
config.json.example      Template konfigurasi
commands/admin/          embed, logsmember, blacklist, panelticket
commands/tools/          uptime
events/                  Handler tombol dan modal pendaftaran
utils/                   Status monitor dan error monitoring
```

### Keamanan

- **Jangan pernah commit `config.json`.** File itu berisi token bot. Masukkan ke `.gitignore`. Jika token pernah bocor, segera reset di Developer Portal.
- Form pendaftaran berisi data pribadi (nama, umur). Jaga agar thread tujuannya hanya bisa dilihat staff.

### Kredit

Dibuat oleh **Rajell**. Pertanyaan: [Discord (House Rajell)](https://discord.gg/gNwc47m3QP) | [YouTube](https://youtube.com/@Rajell)
