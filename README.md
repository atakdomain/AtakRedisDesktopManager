# Atak Redis Desktop Manager

**Atak Redis Desktop Manager** is a fast, keyboard-first **Redis GUI** for Windows and Linux: a desktop Redis client
built with Tauri 2 (Rust) and Svelte 5. It was written as a replacement for **Another Redis Desktop Manager (ARDM)**,
and your ARDM connections come over in one click on first launch.

![Atak Redis Desktop Manager, a Redis GUI for Windows and Linux, showing the key tree and a JSON value editor](docs/screenshots/atak-redis-desktop-manager-key-browser.png)

**[Download for Windows and Linux](https://github.com/atakdomain/AtakRedisDesktopManager/releases/latest)** ·
[Project page](https://www.yavuzyazici.com/redis-gui) · [Türkçe](#türkçe)

## Features

- **Import from ARDM.** On first launch the app finds ARDM's local data (LevelDB) and brings your connections over
  with their passwords, SSH, TLS, Sentinel and Cluster settings. ARDM's data is never touched: a copy is read.
  `.ardm` export files are supported too.
- **Case sensitivity.** `Aa` (Alt+C) toggles case-sensitive search in one click, and the choice is remembered.
  Case-insensitive search is filtered on the server (`[aA]`), and Turkish İ/ı/I/i match correctly. Search modes:
  contains, starts with, exact, glob, regex (Alt+R).
- **Bulk operations.** On a selection, a folder or a search: delete, set TTL, rename or change the prefix (regex `$1`),
  copy or move to another database or connection, export and import (DUMP or readable JSON). Every operation first
  shows a preview with exact counts from the server, an old → new name diff and cancellable progress. On production
  connections you confirm by typing the connection name, and you can take a backup before deleting. Gmail-style
  "select all matches on the server".
- **Speed.** Scanning streams in chunks and the key list is virtualized: 200,000 keys load in about 2.5 seconds and
  scroll at 60 fps. Type and TTL badges are requested only for the rows on screen.
- **Connections.** Standalone, Cluster (its own router, MOVED/ASK), Sentinel, TLS (CA, client certificate, SNI),
  SSH tunnel (password, key, agent; Cluster included), ACL username, read-only mode, environment label.
  Passwords are stored in the operating system's keychain.
- **Editors.** String (Text, JSON, Hex, Base64, Gzip/Deflate/Zlib/Brotli, MsgPack, PHP serialize), hash, list, set,
  sorted set, stream (consumer groups), RedisJSON. Binary keys and values round-trip without loss.
- **Console.** redis-cli style output, command completion and syntax hints, history, confirmation for dangerous
  commands; Pub/Sub and MONITOR; a server panel (INFO, CONFIG, CLIENT LIST) and slow queries.
- **Keyboard.** Ctrl+K command palette, Ctrl+P go to key, Ctrl+` console; light and dark theme; English and Turkish.

## Screenshots

| Bulk rename with an old → new preview | redis-cli style console |
| --- | --- |
| ![Bulk operations in Atak Redis Desktop Manager: renaming 267 Redis keys from session: to auth:session: with a preview of old and new names](docs/screenshots/atak-redis-desktop-manager-bulk-rename-preview.png) | ![Redis console in Atak Redis Desktop Manager with HGETALL, SMEMBERS, TYPE and GET output](docs/screenshots/atak-redis-desktop-manager-redis-console.png) |
| **Import from Another Redis Desktop Manager** | **Dark theme** |
| ![Importing connections from Another Redis Desktop Manager (ARDM) into Atak Redis Desktop Manager](docs/screenshots/atak-redis-desktop-manager-import-from-ardm.png) | ![Atak Redis Desktop Manager in dark theme showing a Redis hash in the value editor](docs/screenshots/atak-redis-desktop-manager-dark-theme.png) |
| **Command palette (Ctrl+K)** | **Start screen** |
| ![Command palette in Atak Redis Desktop Manager](docs/screenshots/atak-redis-desktop-manager-command-palette.png) | ![Atak Redis Desktop Manager start screen with saved Redis connections and keyboard shortcuts](docs/screenshots/atak-redis-desktop-manager-home.png) |

## Switching from Another Redis Desktop Manager

1. Install Atak Redis Desktop Manager from the
   [Releases page](https://github.com/atakdomain/AtakRedisDesktopManager/releases/latest).
2. On first launch it finds ARDM's local data and offers to import your connections, with their passwords, SSH, TLS,
   Sentinel and Cluster settings. ARDM keeps working as before: only a copy of its data is read.
3. Moving to another computer? Import an `.ardm` export file instead.

## Install

Download from the [Releases page](https://github.com/atakdomain/AtakRedisDesktopManager/releases/latest):

- **Windows:** run `Atak.Redis.Desktop.Manager_<version>_x64-setup.exe`.
- **Linux, any distribution (AppImage):**

  ```bash
  chmod +x Atak.Redis.Desktop.Manager_*_amd64.AppImage
  ./Atak.Redis.Desktop.Manager_*_amd64.AppImage
  ```

- **Ubuntu, Debian (`.deb`):**

  ```bash
  sudo apt install ./Atak.Redis.Desktop.Manager_*_amd64.deb
  ```

- **Fedora, openSUSE (`.rpm`):**

  ```bash
  sudo dnf install ./Atak.Redis.Desktop.Manager-*.rpm
  ```

## FAQ

**Can I import my connections from Another Redis Desktop Manager?**
Yes. On first launch the app finds ARDM's local data and imports connections with their passwords, SSH, TLS,
Sentinel and Cluster settings. ARDM's data is not changed. `.ardm` export files work as well.

**Does it support Redis Cluster and Sentinel?**
Yes. Cluster has its own router that follows MOVED/ASK redirects; Sentinel connections are supported too.

**Can I connect over SSH or TLS?**
Yes. TLS with a CA, a client certificate and SNI; SSH tunnels with a password, a key or an agent, Cluster included.

**Where are my passwords stored?**
In your operating system's keychain.

**Is there a macOS version?**
There's no macOS package yet; releases are built for Windows and Linux.

## Development

Requirements: [Bun](https://bun.sh), Rust (stable) and Tauri's
[platform prerequisites](https://v2.tauri.app/start/prerequisites/).

```bash
bun install
bun run app            # opens the app in development mode
bun run dev            # UI only, in the browser with a mock backend
bun run check          # svelte-check
bun run test           # vitest
cargo test --manifest-path src-tauri/Cargo.toml
bun tauri build        # packages
```

For integration tests against a real Redis, local throwaway instances (standalone, ACL, TLS, Cluster, Sentinel, SSH)
are started in WSL; the tests connect only to these:

```bash
wsl -d <distro> -u root -- bash scripts/dev-redis.sh start
wsl -d <distro> -u root -- bash scripts/dev-redis-seed.sh 6390 0 20000
cargo test --manifest-path src-tauri/Cargo.toml -- --ignored --test-threads=1
```

Architecture and the IPC contract: [docs/architecture.md](docs/architecture.md).

---

Developed by [Yavuz Selim Yazıcı](https://www.yavuzyazici.com) at [Atak Domain](https://www.atakdomain.com).

## Türkçe

### Atak Redis Desktop Manager: Windows ve Linux için hızlı Redis GUI

**Atak Redis Desktop Manager**, Windows ve Linux için hızlı, klavyeyle yönetilen bir **Redis masaüstü yöneticisi**:
Tauri 2 + Rust arka uç, Svelte 5 arayüz. **Another Redis Desktop Manager'ın (ARDM)** yerine geçmek üzere yazıldı;
bağlantılar ilk açılışta tek tıkla aktarılır.

**[Windows ve Linux için indir](https://github.com/atakdomain/AtakRedisDesktopManager/releases/latest)** ·
[Proje sayfası](https://www.yavuzyazici.com/tr/redis-gui)

### Öne çıkanlar

- **ARDM'den aktarım** — ilk açılışta ARDM'nin yerel verisi (LevelDB) bulunur, bağlantılar parola, SSH, TLS,
  Sentinel ve Cluster ayarlarıyla gelir. ARDM verisine dokunulmaz (kopyası okunur). `.ardm` dışa aktarım dosyası da
  desteklenir.
- **Büyük/küçük harf** — aramada `Aa` (Alt+C) tek tıkla açılıp kapanır, seçim hatırlanır. Duyarsız arama sunucuda
  süzülür (`[aA]`), Türkçe İ/ı/I/i doğru eşleşir. Arama türleri: içerir, ile başlar, tam, glob, regex (Alt+R).
- **Toplu işlemler** — seçim, klasör ya da arama üzerinde sil, TTL, yeniden adlandır/öneki değiştir (regex `$1`),
  başka veritabanına/bağlantıya kopyala-taşı, dışa/içe aktar (DUMP ya da okunabilir JSON). Her işlemden önce sunucuda
  kesin sayımlı önizleme, eski → yeni ad farkı, iptal edilebilir ilerleme; canlı ortamda bağlantı adı yazılarak onay;
  silmeden önce yedek seçeneği. Gmail tarzı "sunucudaki tüm eşleşenleri seç".
- **Hız** — tarama parça parça akar, liste sanaldır; 200.000 anahtar ~2,5 sn'de yüklenir ve 60 fps kayar.
  Tür/TTL rozetleri yalnızca görünen satırlar için istenir.
- **Bağlantılar** — tekil, Cluster (kendi yönlendiricisi, MOVED/ASK), Sentinel, TLS (CA, istemci sertifikası,
  SNI), SSH tüneli (parola, anahtar, agent; Cluster dahil), ACL kullanıcı adı, salt okunur mod, ortam etiketi.
  Parolalar işletim sisteminin anahtar zincirinde saklanır.
- **Editörler** — string (Metin, JSON, Hex, Base64, Gzip/Deflate/Zlib/Brotli, MsgPack, PHP serialize), hash, list,
  set, sorted set, stream (tüketici grupları), RedisJSON. İkili anahtar ve değerler kayıpsız.
- **Konsol** — redis-cli biçiminde çıktı, komut tamamlama ve sözdizimi ipucu, geçmiş, tehlikeli komut onayı;
  Pub/Sub ve MONITOR; sunucu paneli (INFO, CONFIG, CLIENT LIST), yavaş sorgular.
- **Klavye** — Ctrl+K komut paleti, Ctrl+P anahtara git, Ctrl+` konsol; açık/koyu tema; Türkçe ve İngilizce.

### Kurulum

[Releases](https://github.com/atakdomain/AtakRedisDesktopManager/releases/latest) sayfasından: Windows için
`-setup.exe`, Linux için `.AppImage` (`chmod +x` ile çalıştırılabilir yapıp açın), Ubuntu/Debian için `.deb`
(`sudo apt install ./Atak.Redis.Desktop.Manager_*_amd64.deb`) ya da Fedora/openSUSE için `.rpm`
(`sudo dnf install ./Atak.Redis.Desktop.Manager-*.rpm`). macOS paketi henüz yok.

### Geliştirme

Gereksinimler: [Bun](https://bun.sh), Rust (stable), Tauri'nin
[platform bağımlılıkları](https://v2.tauri.app/start/prerequisites/). Komutlar yukarıdaki
[Development](#development) bölümüyle aynı. Gerçek Redis'e karşı entegrasyon testleri için yerel, geçici örnekler
(tekil, ACL, TLS, Cluster, Sentinel, SSH) WSL'de başlatılır; testler yalnızca bunlara bağlanır.

Mimari ve IPC sözleşmesi: [docs/architecture.md](docs/architecture.md).

Geliştiren: [Yavuz Selim Yazıcı](https://www.yavuzyazici.com), [Atak Domain](https://www.atakdomain.com) bünyesinde.
