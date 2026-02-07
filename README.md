<div align="center">
  
# dconnect

**Discord kullanıcı token’ı ile bir voice channel’a bağlanan CLI aracı.**  
Gateway + Voice + UDP handshake dahil, _gerçek_ voice bağlantısı kurar.

> Eğitimsel ve deneysel amaçlıdır. Token’la oynuyorsan risk sende.

</div>

---

## ✨ Özellikler

- Discord **Gateway v10** bağlantısı
- **Gerçek voice channel** bağlantısı (bot değil, user token)
- Voice WebSocket + UDP discovery
- Otomatik heartbeat yönetimi
- Mute / Deaf opsiyonları
- Event tabanlı mimari  
  (`READY`, `VOICE_STATE_UPDATE`, `VOICE_SERVER_UPDATE`)
- Tek komut, hızlı bağlantı

---

## ⚠️ Güvenlik Uyarısı

Bu araç **doğrudan Discord hesabına bağlanır**.

- Token’ını **ASLA** paylaşma
- Ana hesabında kullanman önerilmez
- Discord ToS ihlali riski vardır
- **Educational purposes only**

Uygulama çalışmadan önce bu uyarıyı zaten terminalde gösterir.

---

## 📦 Kurulum

Node.js **18+** gereklidir.

```bash
npm install -g dconnect
```

veya projeden:

```bash
pnpm install
```

---

## 🚀 Kullanım

```bash
dconnect <token> --guild <guild_id> --channel <channel_id>
```

### Gerekli Parametreler

- `<token>` → Discord **user token**
- `--guild, -g` → Sunucu (Guild) ID
- `--channel, -c` → Voice Channel ID

### Opsiyonlar

| Flag         | Açıklama            |
| ------------ | ------------------- |
| `--mute, -m` | Sese kapalı gir     |
| `--deaf, -d` | Kulaklık kapalı gir |
| `--help`     | Yardım menüsü       |
| `--version`  | Versiyon bilgisi    |

---

## 🧪 Örnek

```bash
dconnect MTIzNDU2Nzg5... --guild 123456789012345678 --channel 987654321098765432 --mute
```

Başarılı bağlantıdan sonra:

- Gateway bağlantısı kurulur
- Voice server + state alınır
- UDP discovery yapılır
- Voice WebSocket hazır olur
- Hesap voice channel’a girer

Çıkmak için:

```bash
Ctrl + C
```

---

## 🧠 Teknik Detaylar

- Discord Gateway **v10**
- Voice protocol **v4**
- Encryption mode: `xsalsa20_poly1305`
- UDP discovery + SSRC handling
- Tamamen **EventEmitter** tabanlı yapı

---

## 📜 Lisans

MIT License  
© 2025

---

> Bu proje bot değildir.  
> User token kullanır.  
> Ne yaptığını bilmiyorsan kullanma.
