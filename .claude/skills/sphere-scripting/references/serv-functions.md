# Sunucu olay fonksiyonları (f_on*)
<!-- Üretildi: SphereServer-56TX/utilities/scripting-skill.ps1. Elle değiştirilmez; motor değişince yeniden üretilir. -->

Motorun belirli olaylarda çağırdığı, pakette `[FUNCTION f_on...]` olarak tanımlanan fonksiyonlar ve paketin başlarındaki açıklamaları (`functions/functions_serv_triggers.scp`; 56TX'in eklediklerinin kaynağı emulatörün `docs/sphere_serv_triggers_56TX.scp`'si). Tanımlı olmayan fonksiyon hiçbir şeyi değiştirmez; tanımlıysa gövdesi olayda çalışır. 56T'nin eski adları da tanınır (CLAUDE.md Bölüm 4, Sunucu fonksiyonları).

## İçindekiler

- f_onaccount_connect
- f_onaccount_login
- f_onaccount_login_fail
- f_onaccount_logout
- f_onaccount_create
- f_onaccount_delete
- f_onaccount_pwchange
- f_onaccount_pinchange
- f_onaccount_block
- f_onaccount_unblock
- f_onaccount_emailsent
- f_onaccount_emailfail
- f_onaccount_emailcheck
- f_onweb_account_create
- f_onweb_account_update
- f_onweb_account_delete
- f_onchar_create_init
- f_onchar_create
- f_onchar_setup_player
- f_onchar_delete
- f_onchar_login_client
- f_onchar_logout_client
- f_onchar_disconnect_client
- f_onchar_create_npc
- f_onobj_delete
- f_onitem_create
- f_onmulti_create
- f_onmulti_delete
- f_axis_preload
- f_onclient_exceed_network_quota
- f_onclient_ping_flood
- f_onclient_cheat
- f_onclient_version
- f_onclient_program
- f_onclient_webidentity
- f_onclient_badpacket
- f_onclient_packetmap
- f_onclient_sessioncrypt
- f_onclient_loginchain
- f_onclient_charlistgate
- f_onclient_build
- f_onclient_integrity
- f_onclient_heartbeat
- f_onclient_input
- f_onclient_char_takeover
- f_onclient_processlist
- f_onclient_netinfo
- f_onclient_sitestatus
- f_onclient_account_create
- f_onclient_report
- f_onserver_start
- f_onserver_exit
- f_onserver_exit_later
- f_onserver_mode
- f_onserver_shutdown
- f_onserver_restart
- f_onserver_timer
- f_onserver_broadcast
- f_onserver_restock
- f_onserver_tick_slow
- f_onserver_gc
- f_onserver_ldbbackup
- f_onserver_gmpage
- f_onserver_ticket
- f_onserver_report
- f_onserver_console_cmd
- f_onserver_http_request
- f_onserver_script_error
- f_onserver_save_before
- f_onserver_save
- f_onserver_save_try
- f_onserver_save_stage
- f_onserver_save_force
- f_onserver_save_ok
- f_onserver_save_fail
- f_onserver_save_finished
- f_onserver_lowdisk
- f_onserver_resync_start
- f_onserver_resync_restart
- f_onserver_resync_success
- f_onserver_resync_failed
- f_onserver_blockip
- f_onserver_unblockip
- f_onserver_connectreq_ex
- f_onserver_connection_acquired
- f_onserver_window_minimize
- f_onserver_window_restore
- f_onserver_onclose_query
- f_onserver_db_connect
- f_onserver_db_close
- f_onserver_db_query
- f_onserver_db_execute
- f_onserver_db_tick
- f_onworldmap_room
- f_onvoice
- f_onprofileshare

## f_onaccount_connect

```
EN: Called when a client logs in with an account name and password, before the password is checked.
    Variables:
      LOCAL.Account  --> account name given
      LOCAL.Password --> password given
    Return:
      0 --> check the password as usual (default)
      1 --> disconnect the client as if the password were wrong
      6 --> skip the password check (the script checks it itself)
TR: Client hesap adı ve şifreyle giriş yapınca, şifre denetlenmeden önce çağrılır.
    Değişkenler:
      LOCAL.Account  --> yazılan hesap adı
      LOCAL.Password --> yazılan şifre
    Dönüş:
      0 --> şifre her zamanki gibi denetlenir (varsayılan)
      1 --> şifre yanlışmış gibi bağlantı kesilir
      6 --> şifre denetlenmez (script kendisi denetler)
```

## f_onaccount_login

```
EN: Called after the client entered the correct password, before the account logs in.
    Variables:
      ARGS            --> account name
      ARGO            --> client
      ARGN1           --> connection type (3 login server, 4 game server, 5 HTTP, 6 telnet, 7 UOG, 8 Axis)
      ARGN2           --> number of other IP addresses with an open session on this account (MaxConnectionsPerAccount)
      LOCAL.OtherIPs  --> those IP addresses, separated by commas
      LOCAL.TamperCount --> 56TX: definite tamper attempts of this IP address within TamperMemory (see the tamper
                            events below); an account that logs in with the real client after them can be marked here
      LOCAL.TamperTotal --> 56TX: all counted attempts of this IP address
    Return:
      0 --> allow the login (default)
      1 --> deny the login
TR: Client doğru şifreyi yazınca, hesap girmeden önce çağrılır.
    Değişkenler:
      ARGS            --> hesap adı
      ARGO            --> client
      ARGN1           --> bağlantı türü (3 giriş sunucusu, 4 oyun sunucusu, 5 HTTP, 6 telnet, 7 UOG, 8 Axis)
      ARGN2           --> hesapta açık oturumu olan öteki IP adresi sayısı (MaxConnectionsPerAccount)
      LOCAL.OtherIPs  --> o IP adresleri, virgülle
      LOCAL.TamperCount --> 56TX: bu IP adresinin TamperMemory içindeki kesin kurcalama denemeleri (aşağıdaki
                            kurcalama olayları); onlardan sonra gerçek client'la giren hesap burada işaretlenebilir
      LOCAL.TamperTotal --> 56TX: bu IP adresinin sayılan bütün denemeleri
    Dönüş:
      0 --> giriş kabul edilir (varsayılan)
      1 --> giriş reddedilir
```

## f_onaccount_login_fail

```
EN: 56TX. Called when a login with an account name and password was refused (login and game server, telnet, Axis).
    Variables:
      ARGS          --> account name given
      ARGO          --> client
      ARGN1         --> connection type (as in f_onaccount_login)
      ARGN2         --> error code (PacketLoginError)
      LOCAL.Reason  --> NoAccount, BadPassword, Blocked, Email, Script, InUse, ServerFull, MaxGuests, MaxTries, BadFormat, Other
      LOCAL.Message --> text sent to the client
      LOCAL.IP      --> IP address of the client
      LOCAL.Tries   --> tries of this IP in the ClientLoginMaxTries window (local IPs are not counted)
    The return value is not used.
TR: 56TX. Hesap adı ve şifreyle giriş reddedilince çağrılır (giriş ve oyun sunucusu, telnet, Axis).
    Değişkenler:
      ARGS          --> yazılan hesap adı
      ARGO          --> client
      ARGN1         --> bağlantı türü (f_onaccount_login'deki gibi)
      ARGN2         --> hata kodu (PacketLoginError)
      LOCAL.Reason  --> NoAccount, BadPassword, Blocked, Email, Script, InUse, ServerFull, MaxGuests, MaxTries, BadFormat, Other
      LOCAL.Message --> client'a giden metin
      LOCAL.IP      --> client'ın IP adresi
      LOCAL.Tries   --> bu IP'nin ClientLoginMaxTries penceresindeki denemesi (yerel IP'ler sayılmaz)
    Dönüş değeri kullanılmaz.
```

## f_onaccount_logout

```
EN: 56TX. Called when a game connection of the account (character selection or in game) closes. The login server
    connection is not counted.
    Variables:
      ARGS           --> account name
      ARGO           --> character played by this connection (empty if none; it may still be in the world, lingering)
      ARGN1          --> other game connections still open on the account (0: the account left the game)
      LOCAL.Duration --> length of the connection (seconds)
      LOCAL.IP       --> IP address of the client
TR: 56TX. Hesabın bir oyun bağlantısı (karakter seçim ekranı ya da oyun) kapanınca çağrılır. Giriş sunucusu bağlantısı
    sayılmaz.
    Değişkenler:
      ARGS           --> hesap adı
      ARGO           --> bu bağlantının oynadığı karakter (yoksa boş; linger'da hâlâ dünyada olabilir)
      ARGN1          --> hesapta açık kalan öteki oyun bağlantıları (0: hesap oyundan çıktı)
      LOCAL.Duration --> bağlantının süresi (saniye)
      LOCAL.IP       --> client'ın IP adresi
```

## f_onaccount_create

```
EN: Called when an account is created while the server runs (not for the accounts loaded at startup).
    Variables:
      ARGS --> account name
    Return:
      0 --> allow (default)
      1 --> deny: the account is deleted
TR: Sunucu çalışırken bir hesap yaratılınca çağrılır (açılışta yüklenen hesaplar için değil).
    Değişkenler:
      ARGS --> hesap adı
    Dönüş:
      0 --> kabul (varsayılan)
      1 --> ret: hesap silinir
```

## f_onaccount_delete

```
EN: Called before an account is deleted.
    Variables:
      ARGS --> account name
    Return:
      0 --> allow (default)
      1 --> deny: the account is not deleted
TR: Bir hesap silinmeden önce çağrılır.
    Değişkenler:
      ARGS --> hesap adı
    Dönüş:
      0 --> kabul (varsayılan)
      1 --> ret: hesap silinmez
```

## f_onaccount_pwchange

```
EN: Called when the password of an account changes (not for the accounts loaded at startup).
    Variables:
      ARGS              --> account name
      LOCAL.Password    --> new password
      LOCAL.OldPassword --> old password (empty if the account had none)
    Return:
      0 --> allow (default)
      1 --> deny: the password does not change
TR: Bir hesabın şifresi değişince çağrılır (açılışta yüklenen hesaplar için değil).
    Değişkenler:
      ARGS              --> hesap adı
      LOCAL.Password    --> yeni şifre
      LOCAL.OldPassword --> eski şifre (hesabın şifresi yoksa boş)
    Dönüş:
      0 --> kabul (varsayılan)
      1 --> ret: şifre değişmez
```

## f_onaccount_pinchange

```
EN: Called when the PIN of an account changes (not for the accounts loaded at startup).
    Variables:
      ARGS         --> account name
      LOCAL.Pin    --> new PIN
      LOCAL.OldPin --> old PIN (empty if the account had none)
    Return:
      0 --> allow (default)
      1 --> deny: the PIN does not change
TR: Bir hesabın PIN'i değişince çağrılır (açılışta yüklenen hesaplar için değil).
    Değişkenler:
      ARGS         --> hesap adı
      LOCAL.Pin    --> yeni PIN
      LOCAL.OldPin --> eski PIN (hesabın PIN'i yoksa boş)
    Dönüş:
      0 --> kabul (varsayılan)
      1 --> ret: PIN değişmez
```

## f_onaccount_block

```
EN: Called before an account is blocked (not for the accounts loaded at startup).
    Variables:
      ARGS --> account name
    Return:
      0 --> allow (default)
      1 --> deny: the account is not blocked
TR: Bir hesap engellenmeden önce çağrılır (açılışta yüklenen hesaplar için değil).
    Değişkenler:
      ARGS --> hesap adı
    Dönüş:
      0 --> kabul (varsayılan)
      1 --> ret: hesap engellenmez
```

## f_onaccount_unblock

```
EN: Called before the block of an account is lifted (not for the accounts loaded at startup).
    Variables:
      ARGS --> account name
    Return:
      0 --> allow (default)
      1 --> deny: the account stays blocked
TR: Bir hesabın engeli kalkmadan önce çağrılır (açılışta yüklenen hesaplar için değil).
    Değişkenler:
      ARGS --> hesap adı
    Dönüş:
      0 --> kabul (varsayılan)
      1 --> ret: hesap engelli kalır
```

## f_onaccount_emailsent

```
EN: 56TX. Called when a mail of the account (ACCOUNT name EMAILMSG <message>) was sent.
    Variables:
      ARGS          --> account name
      LOCAL.Message --> name of the [EMAILMSG] section
      LOCAL.Email   --> address the mail was sent to
TR: 56TX. Hesabın bir maili (ACCOUNT ad EMAILMSG <mesaj>) gönderilince çağrılır.
    Değişkenler:
      ARGS          --> hesap adı
      LOCAL.Message --> [EMAILMSG] bölümünün adı
      LOCAL.Email   --> mailin gittiği adres
```

## f_onaccount_emailfail

```
EN: 56TX. Called when a mail of the account could not be sent. It is tried again later; after 5 failures mails to the
    account stop until EMAILFAIL is set to 0 or the address changes.
    Variables:
      ARGS           --> account name
      LOCAL.Message  --> name of the [EMAILMSG] section
      LOCAL.Email    --> address
      LOCAL.Error    --> error text
      LOCAL.Failures --> failures in a row (EMAILFAIL)
TR: 56TX. Hesabın bir maili gönderilemeyince çağrılır. Sonra yeniden denenir; 5 başarısızlıktan sonra hesaba mail
    gönderimi EMAILFAIL 0 yapılana ya da adres değişene kadar durur.
    Değişkenler:
      ARGS           --> hesap adı
      LOCAL.Message  --> [EMAILMSG] bölümünün adı
      LOCAL.Email    --> adres
      LOCAL.Error    --> hata metni
      LOCAL.Failures --> art arda başarısızlık sayısı (EMAILFAIL)
```

## f_onaccount_emailcheck

```
EN: 56TX. Result of EMAILCHECK (always later, at the earliest in the next tick). The check does not write the address
    to the account: the script sets EMAIL= if the result is good.
    Variables:
      SRC          --> character that started the check (the server if it is gone)
      ARGS         --> account name
      LOCAL.Email  --> address checked
      LOCAL.Result --> 1 usable, 0 rejected
      LOCAL.Reason --> ok, allowed, empty, format, toolong, blocked, limit, busy, nodomain, mx, ip, web, dns (DNS did not answer)
      LOCAL.Detail --> detail (English)
TR: 56TX. EMAILCHECK'in sonucu (her zaman sonradan, en erken bir sonraki turda). Denetim adresi hesaba yazmaz: sonuç
    iyiyse script EMAIL= yapar.
    Değişkenler:
      SRC          --> denetimi başlatan karakter (artık yoksa sunucu)
      ARGS         --> hesap adı
      LOCAL.Email  --> denetlenen adres
      LOCAL.Result --> 1 kullanılabilir, 0 reddedildi
      LOCAL.Reason --> ok, allowed, empty, format, toolong, blocked, limit, busy, nodomain, mx, ip, web, dns (DNS cevap vermedi)
      LOCAL.Detail --> ayrıntı (İngilizce)
```

## f_onweb_account_create

```
EN: 56TX. Called when the site creates an account through the API (POST /v1/accounts, docs/WebLink.md), after all the
    rules passed and before the account is created. The account does not exist yet.
    Variables:
      ARGS                --> name of the new account
      LOCAL.Key           --> API key of the request (sphereApi.ini)
      LOCAL.RequestId     --> X-Request-Id of the request
      LOCAL.IP            --> address the request came from
      LOCAL.Email         --> e-mail address (empty: none)
      LOCAL.EmailVerified --> 1 the site already verified the address, 0 not
      LOCAL.WebUser       --> the site's user id (empty: none)
    Return:
      0 --> allow (default)
      1 --> deny: the site gets 409 refused_by_script, no account is created
TR: 56TX. Site API'den hesap açınca (POST /v1/accounts, docs/WebLink.md), bütün kurallar geçtikten sonra ve hesap
    açılmadan önce çağrılır. Hesap henüz yok.
    Değişkenler:
      ARGS                --> yeni hesabın adı
      LOCAL.Key           --> isteğin API anahtarı (sphereApi.ini)
      LOCAL.RequestId     --> isteğin X-Request-Id'si
      LOCAL.IP            --> isteğin geldiği adres
      LOCAL.Email         --> mail adresi (boş: yok)
      LOCAL.EmailVerified --> 1 site adresi onaylamış, 0 onaylamamış
      LOCAL.WebUser       --> sitenin kullanıcı kimliği (boş: yok)
    Dönüş:
      0 --> kabul (varsayılan)
      1 --> ret: site 409 refused_by_script alır, hesap açılmaz
```

## f_onweb_account_update

```
EN: 56TX. Called when the site changes an account through the API (PATCH /v1/accounts/<name>), after the rules passed
    and before anything is changed. Staff accounts (Counsel and above) are never changed through the API.
    Variables:
      ARGS                --> account name
      LOCAL.Key           --> API key of the request
      LOCAL.RequestId     --> X-Request-Id of the request
      LOCAL.IP            --> address the request came from
      LOCAL.Fields        --> fields changed, comma separated: password_md5, pin_md5, email, email_verified, web_user,
                              logout
      LOCAL.Email         --> e-mail address after the change
      LOCAL.EmailVerified --> 1 or 0 if it changes, empty if not
      LOCAL.WebUser       --> the site's user id after the change
    Return:
      0 --> allow (default)
      1 --> deny: the site gets 409 refused_by_script, nothing changes
TR: 56TX. Site API'den bir hesabı değiştirince (PATCH /v1/accounts/<ad>), kurallar geçtikten sonra ve bir şey
    değişmeden önce çağrılır. Personel hesapları (Counsel ve üstü) API'den hiç değiştirilmez.
    Değişkenler:
      ARGS                --> hesap adı
      LOCAL.Key           --> isteğin API anahtarı
      LOCAL.RequestId     --> isteğin X-Request-Id'si
      LOCAL.IP            --> isteğin geldiği adres
      LOCAL.Fields        --> değişen alanlar, virgülle: password_md5, pin_md5, email, email_verified, web_user, logout
      LOCAL.Email         --> değişiklikten sonraki mail adresi
      LOCAL.EmailVerified --> değişiyorsa 1 ya da 0, değişmiyorsa boş
      LOCAL.WebUser       --> değişiklikten sonraki sitenin kullanıcı kimliği
    Dönüş:
      0 --> kabul (varsayılan)
      1 --> ret: site 409 refused_by_script alır, hiçbir şey değişmez
```

## f_onweb_account_delete

```
EN: 56TX. Called before the site deletes an account through the API (DELETE /v1/accounts/<name>). Only accounts the API
    created that never logged in and have no characters can be deleted.
    Variables:
      ARGS            --> account name
      LOCAL.Key       --> API key of the request
      LOCAL.RequestId --> X-Request-Id of the request
      LOCAL.IP        --> address the request came from
    Return:
      0 --> allow (default)
      1 --> deny: the site gets 409 refused_by_script, the account stays
TR: 56TX. Site API'den bir hesabı silmeden önce çağrılır (DELETE /v1/accounts/<ad>). Sadece API'nin açtığı, hiç
    girilmemiş ve karakteri olmayan hesap silinebilir.
    Değişkenler:
      ARGS            --> hesap adı
      LOCAL.Key       --> isteğin API anahtarı
      LOCAL.RequestId --> isteğin X-Request-Id'si
      LOCAL.IP        --> isteğin geldiği adres
    Dönüş:
      0 --> kabul (varsayılan)
      1 --> ret: site 409 refused_by_script alır, hesap kalır
****************************************************************************
Char / Karakter
****************************************************************************
```

## f_onchar_create_init

```
EN: Called on the client when it sends the new character, before it is created. The 0.56T name
    f_onchar_create_player_init also works (do not define both).
    Variables:
      ARGN1                --> feature flags sent by the client (writable, not used)
      ARGN2                --> profession (writable; 0 advanced, 1 warrior, 2 mage, 3 blacksmith, 4 necromancer, 5 paladin,
                               6 samurai, 7 ninja)
      ARGN3                --> race (writable; 1 human, 2 elf, 3 gargoyle)
      ARGS                 --> account name
      ARGO                 --> client
      LOCAL.EXTRASKILL.KEY --> fourth skill chosen by the client
      LOCAL.EXTRASKILL.VAL --> its value in tenths (500 = 50.0)
    Return:
      0 --> allow (default)
      1 --> deny the creation
TR: Client yeni karakteri gönderince, karakter yaratılmadan önce client'ın üzerinde çağrılır. 0.56T'nin adı
    f_onchar_create_player_init de çalışır (ikisini birden tanımlamayın).
    Değişkenler:
      ARGN1                --> client'ın gönderdiği özellik bayrakları (yazılabilir, kullanılmaz)
      ARGN2                --> meslek (yazılabilir; 0 advanced, 1 warrior, 2 mage, 3 blacksmith, 4 necromancer, 5 paladin,
                               6 samurai, 7 ninja)
      ARGN3                --> ırk (yazılabilir; 1 insan, 2 elf, 3 gargoyle)
      ARGS                 --> hesap adı
      ARGO                 --> client
      LOCAL.EXTRASKILL.KEY --> client'ın seçtiği dördüncü skill
      LOCAL.EXTRASKILL.VAL --> değeri, onda bir (500 = 50.0)
    Dönüş:
      0 --> kabul (varsayılan)
      1 --> yaratma reddedilir
EN: Every new character is human (56b/T); delete the line to keep the race chosen in the client.
TR: Her yeni karakter insan olur (56b/T); client'ta seçilen ırk kalsın diye satırı silin.
```

## f_onchar_create

```
EN: Called on the client after the new character was created; SRC the character. The 0.56T name
    f_onchar_create_player also works (do not define both).
    Variables (read only):
      SRC                  --> new character
      ARGN1, ARGN2, ARGN3  --> feature flags, profession and race (as in f_onchar_create_init)
      ARGS                 --> account name
      ARGO                 --> client
      LOCAL.EXTRASKILL.KEY --> fourth skill chosen by the client
      LOCAL.EXTRASKILL.VAL --> its value in tenths (500 = 50.0)
    Return:
      0 --> allow (default)
      1 --> deny: the character is deleted
TR: Yeni karakter yaratıldıktan sonra client'ın üzerinde çağrılır; SRC karakter. 0.56T'nin adı f_onchar_create_player
    de çalışır (ikisini birden tanımlamayın).
    Değişkenler (salt okunur):
      SRC                  --> yeni karakter
      ARGN1, ARGN2, ARGN3  --> özellik bayrakları, meslek ve ırk (f_onchar_create_init'teki gibi)
      ARGS                 --> hesap adı
      ARGO                 --> client
      LOCAL.EXTRASKILL.KEY --> client'ın seçtiği dördüncü skill
      LOCAL.EXTRASKILL.VAL --> değeri, onda bir (500 = 50.0)
    Dönüş:
      0 --> kabul (varsayılan)
      1 --> ret: karakter silinir
EN: Creation data of the character: profession and race.
TR: Karakterin yaratılma bilgisi: meslek ve ırk.
```

## f_onchar_setup_player

```
EN: Called on the new character (SRC the character) after it entered the game for the first time; not called if
    @Login returned 1.
TR: Yeni karakter oyuna ilk girdikten sonra karakterin üzerinde (SRC karakter) çağrılır; @Login 1 döndüyse çağrılmaz.
```

## f_onchar_delete

```
EN: Called on the character (SRC the character) before a player character is deleted. The 0.56T name
    f_onchar_delete_player also works (do not define both). With ScriptDialect 56b, 56c or 56T it is called only when
    the character is deleted from the client's character selection screen; with 56d or X for every player character
    that is deleted (by a GM or a script too).
    Variables:
      ARGO --> client deleting it (only from the character selection screen)
    Return:
      0 --> allow (default)
      1 --> deny: the character is not deleted (a forced delete, REMOVE 1, cannot be denied)
TR: Bir oyuncu karakteri silinmeden önce karakterin üzerinde (SRC karakter) çağrılır. 0.56T'nin adı
    f_onchar_delete_player de çalışır (ikisini birden tanımlamayın). ScriptDialect 56b, 56c ya da 56T'de sadece karakter
    client'ın karakter seçim ekranından silinirken; 56d ya da X'te silinen her oyuncu karakteri için (GM'in ve script'in
    sildiği de) çağrılır.
    Değişkenler:
      ARGO --> silen client (sadece karakter seçim ekranından)
    Dönüş:
      0 --> kabul (varsayılan)
      1 --> ret: karakter silinmez (zorla silme, REMOVE 1, reddedilemez)
```

## f_onchar_login_client

```
EN: Called when a player character enters the game (SRC the character). The values are not read back.
    Variables:
      ARGN1 --> 1: the client took back its character still in the world (lingering)
      ARGN2 --> 1: login without messages
TR: Bir oyuncu karakteri oyuna girince çağrılır (SRC karakter). Değerler geri okunmaz.
    Değişkenler:
      ARGN1 --> 1: client hâlâ dünyada olan (linger'daki) karakterini geri aldı
      ARGN2 --> 1: mesajsız giriş
```

## f_onchar_logout_client

```
EN: Called when the client of a player character logs out, before @LogOut (SRC the character). The values are not read
    back.
    Variables:
      ARGN1 --> time the character stays in the world (seconds)
      ARGN2 --> 1: the character can leave at once
TR: Bir oyuncu karakterinin client'ı çıkış yapınca, @LogOut'tan önce çağrılır (SRC karakter). Değerler geri okunmaz.
    Değişkenler:
      ARGN1 --> karakterin dünyada kalacağı süre (saniye)
      ARGN2 --> 1: karakter hemen çıkabilir
```

## f_onchar_disconnect_client

```
EN: Called when a player character leaves the world (instant logout, end of the linger time, DISCONNECT; SRC the
    character).
TR: Bir oyuncu karakteri dünyadan çıkınca çağrılır (anında çıkış, linger süresinin sonu, DISCONNECT; SRC karakter).
```

## f_onchar_create_npc

```
EN: Called when an NPC is created from its script, before @Create. Called often (spawns, summons).
    Variables:
      ARGO --> the NPC
TR: Bir NPC script'inden yaratılırken, @Create'ten önce çağrılır. Sık çağrılır (spawn, summon).
    Değişkenler:
      ARGO --> NPC
****************************************************************************
Object, item, multi / Nesne, eşya, multi
****************************************************************************
```

## f_onobj_delete

```
EN: Called once when an item or a character is deleted; the object is still in the world. Called often.
    Variables:
      ARGN1 --> UID of the object
      ARGO  --> the object
TR: Bir eşya ya da karakter silinirken bir kez çağrılır; nesne henüz dünyada. Sık çağrılır.
    Değişkenler:
      ARGN1 --> nesnenin UID'si
      ARGO  --> nesne
```

## f_onitem_create

```
EN: Called when an item is created from its script, before @Create. Called very often (loot, spawns, crafting).
    Variables:
      ARGO --> the item
TR: Bir eşya script'inden yaratılırken, @Create'ten önce çağrılır. Çok sık çağrılır (loot, spawn, üretim).
    Değişkenler:
      ARGO --> eşya
```

## f_onmulti_create

```
EN: Called on the multi (house, ship) after it was placed; SRC the character placing it.
TR: Multi (ev, gemi) yerleştirildikten sonra multi'nin üzerinde çağrılır; SRC yerleştiren karakter.
```

## f_onmulti_delete

```
EN: Called once on the multi when it is deleted; its components are still in place.
TR: Multi silinirken multi'nin üzerinde bir kez çağrılır; parçaları henüz yerinde.
****************************************************************************
Client
****************************************************************************
```

## f_axis_preload

```
EN: Called on the client every time someone connects with Axis to read the server's data.
    Variables:
      LOCAL.Account --> account name
      LOCAL.IP      --> IP address
    Return:
      0 --> deny without a message
      1 --> deny with a message
      2 --> allow (default)
TR: Biri Axis ile sunucunun verilerini okumak için her bağlandığında client'ın üzerinde çağrılır.
    Değişkenler:
      LOCAL.Account --> hesap adı
      LOCAL.IP      --> IP adresi
    Dönüş:
      0 --> mesajsız ret
      1 --> mesajla ret
      2 --> kabul (varsayılan)
EN: To turn Axis off completely use UseAxis=0 in sphere.ini.
TR: Axis'i tamamen kapatmak için sphere.ini'de UseAxis=0.
```

## f_onclient_exceed_network_quota

```
EN: Called when a client exceeded its incoming or outgoing network traffic quota.
    Variables:
      SRC           --> client
      ARGN1         --> 1 outgoing quota, 2 incoming quota
      ARGN2         --> bytes sent or received
      ARGN3         --> bytes allowed (quota)
      LOCAL.Account --> account name ("NA" if none)
      LOCAL.IP      --> IP address
    Return:
      0 --> do nothing, but write the log line
      1 --> do nothing and write no log line
      2 --> disconnect the client and write the log line (default)
TR: Bir client gelen ya da giden ağ trafiği kotasını aşınca çağrılır.
    Değişkenler:
      SRC           --> client
      ARGN1         --> 1 giden kota, 2 gelen kota
      ARGN2         --> gönderilen ya da alınan byte
      ARGN3         --> izin verilen byte (kota)
      LOCAL.Account --> hesap adı (yoksa "NA")
      LOCAL.IP      --> IP adresi
    Dönüş:
      0 --> bir şey yapılmaz, log satırı yazılır
      1 --> bir şey yapılmaz, log satırı da yazılmaz
      2 --> bağlantı kesilir, log satırı yazılır (varsayılan)
```

## f_onclient_ping_flood

```
EN: Called when a client sent more pings than PingFloodMax in the PingFloodWindow.
    Variables:
      SRC           --> client
      ARGN1         --> pings sent
      ARGN2         --> window (seconds)
      ARGN3         --> PingFloodMax
      LOCAL.Account --> account name
      LOCAL.IP      --> IP address
    Return:
      0 --> only write the log line
      1 --> do nothing
      2 --> PingFloodAction (disconnect if it is not 0) (default)
TR: Bir client PingFloodWindow içinde PingFloodMax'tan çok ping gönderince çağrılır.
    Değişkenler:
      SRC           --> client
      ARGN1         --> gönderilen ping
      ARGN2         --> pencere (saniye)
      ARGN3         --> PingFloodMax
      LOCAL.Account --> hesap adı
      LOCAL.IP      --> IP adresi
    Dönüş:
      0 --> sadece log satırı yazılır
      1 --> bir şey yapılmaz
      2 --> PingFloodAction (0 değilse bağlantı kesilir) (varsayılan)
```

## f_onclient_cheat

```
EN: 56TX. Called when a server-side cheat protection finds something: WalkSpeedCheck (walking faster than the
    client allows, e.g. a speed hack) or the double-click limits (DClickDelay/DClickBurst, DClickSameItemDelay,
    DClickSameCharDelay). At most once per type every 10 seconds; the findings in between are counted. The engine
    never kicks or bans: decide here.
    Variables:
      SRC            --> client
      ARGS           --> type: walkspeed, dclick, dclick_item, dclick_char
      ARGN1          --> findings since the last call of this type
      ARGN2          --> walkspeed: speed in percent of the client's own speed (0 = not measurable);
                         dclick*: how many ms too early
      ARGN3          --> 1 the step or the double-click was blocked, 0 only reported (WalkSpeedCheck=1)
      ARGO           --> dclick*: the double-clicked object
      LOCAL.Account  --> account name
      LOCAL.IP       --> IP address
      LOCAL.PingRate --> 0x73 pings in the last 10 seconds (ClassicUO sends one per second; more = faster clock)
    Return:
      1 --> no log line (the audit record is still written)
TR: 56TX. Sunucu tarafı bir hile koruması bir şey bulunca çağrılır: WalkSpeedCheck (client'ın izin verdiğinden hızlı
    yürüme, ör. speed hack) ya da çift tık sınırları (DClickDelay/DClickBurst, DClickSameItemDelay,
    DClickSameCharDelay). Tür başına 10 saniyede en çok bir kez; aradaki bulgular sayılır. Motor kimseyi atmaz ya da
    yasaklamaz: karar burada.
    Değişkenler:
      SRC            --> client
      ARGS           --> tür: walkspeed, dclick, dclick_item, dclick_char
      ARGN1          --> bu türün son çağrısından beri bulgu
      ARGN2          --> walkspeed: hız, client'ın kendi hızının yüzdesi (0 = ölçülemedi);
                         dclick*: kaç ms erken
      ARGN3          --> 1 adım ya da çift tık engellendi, 0 sadece bildirildi (WalkSpeedCheck=1)
      ARGO           --> dclick*: çift tıklanan nesne
      LOCAL.Account  --> hesap adı
      LOCAL.IP       --> IP adresi
      LOCAL.PingRate --> son 10 saniyedeki 0x73 ping'i (ClassicUO saniyede bir atar; fazlası hızlı saat)
    Dönüş:
      1 --> log satırı yazılmaz (olay kaydı yine yazılır)
```

## f_onclient_version

```
EN: 56TX. Called once per login server connection, after the login, when the version the client reports is known.
    Variables:
      SRC, ARGO     --> client
      ARGS          --> version ("7.0.102.3")
      ARGN1         --> version number (old format, 7010203)
      ARGN2         --> client type (0 2D, 1 3D, 2 KR, 3 EC)
      LOCAL.Type    --> 2D, 3D, KR, EC
      LOCAL.Account --> account name
      LOCAL.IP      --> IP address
    Return:
      0 --> continue (default)
      1 --> login error (version) and disconnect
TR: 56TX. Giriş sunucusu bağlantısı başına bir kez, girişten sonra client'ın bildirdiği sürüm belli olunca çağrılır.
    Değişkenler:
      SRC, ARGO     --> client
      ARGS          --> sürüm ("7.0.102.3")
      ARGN1         --> sürüm numarası (eski biçim, 7010203)
      ARGN2         --> client türü (0 2D, 1 3D, 2 KR, 3 EC)
      LOCAL.Type    --> 2D, 3D, KR, EC
      LOCAL.Account --> hesap adı
      LOCAL.IP      --> IP adresi
    Dönüş:
      0 --> devam (varsayılan)
      1 --> giriş hatası (sürüm), bağlantı kesilir
```

## f_onclient_program

```
EN: 56TX. Called once the server knows which client program the player uses (detected from the client's behaviour).
    Variables:
      SRC           --> client
      ARGS          --> program name
      ARGN1         --> program (0 unknown, 1 OSI, 2 ClassicUO, 3 Orion)
      ARGN2         --> confidence (0-3)
      ARGN3         --> variant (0 none, 1 UOSoft, 2 Web)
      LOCAL.Variant --> variant name
      LOCAL.Hints   --> signs that were seen
      LOCAL.Account --> account name
      LOCAL.IP      --> IP address
    The return value is not used.
TR: 56TX. Sunucu oyuncunun hangi client programını kullandığını anlayınca (client'ın davranışından) bir kez çağrılır.
    Değişkenler:
      SRC           --> client
      ARGS          --> programın adı
      ARGN1         --> program (0 bilinmiyor, 1 OSI, 2 ClassicUO, 3 Orion)
      ARGN2         --> güven (0-3)
      ARGN3         --> varyant (0 yok, 1 UOSoft, 2 Web)
      LOCAL.Variant --> varyantın adı
      LOCAL.Hints   --> görülen işaretler
      LOCAL.Account --> hesap adı
      LOCAL.IP      --> IP adresi
    Dönüş değeri kullanılmaz.
```

## f_onclient_webidentity

```
EN: 56TX. Called when a ClassicUO Web client sends its identity through the Web Game Proxy.
    Variables:
      SRC                --> client
      ARGN1              --> 0 login server connection (account known), 1 game server connection (account not known yet)
      LOCAL.UserId       --> user id on the web site
      LOCAL.ConnectingIp --> the player's real IP address
      LOCAL.AuthProvider --> login provider
      LOCAL.AuthUsername --> user name at the provider
      LOCAL.AuthId       --> id at the provider
      LOCAL.Role         --> role on the web site
      LOCAL.IP           --> IP address of the connection
      LOCAL.ProxyIP      --> IP address of the proxy
      LOCAL.Account      --> account name (empty if not known yet)
    Return:
      0 --> continue (default)
      1 --> refuse the connection
TR: 56TX. ClassicUO Web client'ı kimliğini Web Game Proxy üzerinden gönderince çağrılır.
    Değişkenler:
      SRC                --> client
      ARGN1              --> 0 giriş sunucusu bağlantısı (hesap belli), 1 oyun sunucusu bağlantısı (hesap henüz belli değil)
      LOCAL.UserId       --> sitedeki kullanıcı kimliği
      LOCAL.ConnectingIp --> oyuncunun gerçek IP adresi
      LOCAL.AuthProvider --> giriş sağlayıcısı
      LOCAL.AuthUsername --> sağlayıcıdaki kullanıcı adı
      LOCAL.AuthId       --> sağlayıcıdaki kimlik
      LOCAL.Role         --> sitedeki rol
      LOCAL.IP           --> bağlantının IP adresi
      LOCAL.ProxyIP      --> proxy'nin IP adresi
      LOCAL.Account      --> hesap adı (henüz belli değilse boş)
    Dönüş:
      0 --> devam (varsayılan)
      1 --> bağlantı reddedilir
```

## f_onclient_badpacket

```
EN: 56TX. Called when an unknown packet or a packet with an invalid length arrives on a game connection.
    Variables:
      SRC, ARGO     --> client
      ARGN1         --> packet id
      ARGN2         --> length (data dropped)
      ARGN3         --> disconnect (writable): 1 for an invalid length, 0 for an unknown packet. With 0 the data is
                        dropped and the connection stays.
      LOCAL.Reason  --> Length, Unknown
      LOCAL.IP      --> IP address
      LOCAL.Account --> account name (empty if none)
TR: 56TX. Oyun bağlantısında bilinmeyen ya da uzunluğu geçersiz paket gelince çağrılır.
    Değişkenler:
      SRC, ARGO     --> client
      ARGN1         --> paket kodu
      ARGN2         --> uzunluk (atılan veri)
      ARGN3         --> bağlantı kesilecek mi (yazılabilir): uzunluğu geçersiz pakette 1, bilinmeyen pakette 0. 0'da
                        veri atılır, bağlantı kalır.
      LOCAL.Reason  --> Length, Unknown
      LOCAL.IP      --> IP adresi
      LOCAL.Account --> hesap adı (yoksa boş)
****************************************************************************
56TX: tamper events / kurcalama olayları (docs/ClientApi.md 33, 34, 35)
****************************************************************************
EN: Every protection layer calls its own function when it refuses an attempt or sees tampering:
      f_onclient_packetmap     packet map (PacketMap)
      f_onclient_sessioncrypt  session encryption (SessionCrypt): handshake and records
      f_onclient_loginchain    login chain (LoginChain): the proof of the launch notice
      f_onclient_charlistgate  character list checks: client report, pin and two-factor limits
      f_onclient_build         build proof (API: launch notice, account and profile requests)
      f_onclient_integrity     the TX client's findings about its own process: debugger, injection, patched code
      f_onclient_heartbeat     the heartbeat of the integrity scan: a silenced or stalled scan, a wrong native proof
      f_onclient_input         input of another program in the TX client (SendInput, PostMessage, remote desktop):
                               the script lets it pass or stops it
    The server blocks nobody by itself. It writes its log line as before, counts the attempt for the IP address
    (for TamperMemory minutes, sphere.ini; default one day) and calls the function: the script decides.
    Variables common to the eight functions:
      LOCAL.Reason    --> what happened (the names are listed at each function)
      LOCAL.IP        --> IP address
      LOCAL.Account   --> account name (empty while it is not known)
      LOCAL.Device    --> device id of the client's launch notice (empty while it is not known)
      LOCAL.Definite  --> 1: the real TX client never does this (tampering). 0: an honest player can end up here too
                          (old client, wrong clock, changed server key, overlay or antivirus)
      LOCAL.Count     --> attempts of this IP address in this layer within TamperMemory, this one included
      LOCAL.Total     --> its attempts in all layers
      LOCAL.Definites --> those of them that are definite
      LOCAL.Since     --> seconds since its first counted attempt
    Decisions (set them in the function):
      LOCAL.BlockIP=<seconds> --> block the IP address on the game ports, like SERV.BLOCKIP (f_onserver_blockip is
                                  called). The ClassicUO Web proxy is never blocked. The API is not affected.
                                  Mobile and shared (CGNAT) addresses serve many players at once: keep it short.
      LOCAL.BlockAccount=1    --> block the account, like ACCOUNT <name> BLOCK 1 (f_onaccount_block is called)
      LOCAL.Disconnect=1      --> close the connection. Most events close it anyway; it matters where the connection
                                  goes on: integrity findings, heartbeat events, input questions, LoginChain=1, a
                                  client without a report. No effect in f_onclient_build (an API request has no game
                                  connection).
      RETURN 1                --> the same as LOCAL.Disconnect=1 (17-12-2026; older servers ignore it), like the
                                  "RETURN 1 refuses" of the other client functions. The function ends there: set
                                  LOCAL.BlockIP and LOCAL.BlockAccount before it. No other return value is used.
    Honest players produce the reasons that are not definite, and one reason again and again; someone probing the
    protocol produces definite ones and many different ones in a short time. Watch the log for a few days before
    blocking on a rule. Examples (as they would be written in a function):
      IF (<dLOCAL.Definites> >= 3)
          // three definite attempts from this address within TamperMemory: one hour off the game ports
          LOCAL.BlockIP=3600
      ENDIF
      IF (<dLOCAL.Definite>) && !(<ISEMPTY <LOCAL.Account>>)
          SERV.LOG tamper: account <LOCAL.Account>, <LOCAL.Reason>, IP <LOCAL.IP>, device <LOCAL.Device>
      ENDIF
TR: Her koruma katmanı bir denemeyi reddedince ya da kurcalama görünce kendi fonksiyonunu çağırır:
      f_onclient_packetmap     paket haritası (PacketMap)
      f_onclient_sessioncrypt  oturum şifrelemesi (SessionCrypt): el sıkışması ve kayıtlar
      f_onclient_loginchain    giriş zinciri (LoginChain): açılış bildiriminin kanıtı
      f_onclient_charlistgate  karakter listesinin denetimleri: client'ın raporu, pin ve iki adımlı kod sınırları
      f_onclient_build         derleme kanıtı (API: açılış bildirimi, hesap ve profil istekleri)
      f_onclient_integrity     TX client'ının kendi süreci hakkındaki bulguları: debugger, enjeksiyon, yamalı kod
      f_onclient_heartbeat     bütünlük taramasının kalp atışı: susturulan ya da duran tarama, tutmayan native kanıt
      f_onclient_input         TX client'ında başka bir programın girdisi (SendInput, PostMessage, uzak masaüstü):
                               script geçirir ya da durdurur
    Sunucu kendiliğinden kimseyi engellemez. Log satırını eskisi gibi yazar, denemeyi IP adresi için sayar
    (sphere.ini'deki TamperMemory dakika boyunca; varsayılan bir gün) ve fonksiyonu çağırır: kararı script verir.
    Sekiz fonksiyonun ortak değişkenleri:
      LOCAL.Reason    --> ne olduğu (adlar her fonksiyonda yazılı)
      LOCAL.IP        --> IP adresi
      LOCAL.Account   --> hesap adı (henüz bilinmiyorsa boş)
      LOCAL.Device    --> client'ın açılış bildirimindeki cihaz kimliği (henüz bilinmiyorsa boş)
      LOCAL.Definite  --> 1: gerçek TX client'ı bunu hiç yapmaz (kurcalama). 0: dürüst oyuncu da buraya düşebilir
                          (eski client, yanlış saat, değişen sunucu anahtarı, overlay ya da antivirüs)
      LOCAL.Count     --> bu IP adresinin bu katmanda TamperMemory içindeki denemeleri, bu deneme dahil
      LOCAL.Total     --> bütün katmanlardaki denemeleri
      LOCAL.Definites --> onlardan kesin olanlar
      LOCAL.Since     --> sayılan ilk denemesinden beri saniye
    Kararlar (fonksiyonda yazılır):
      LOCAL.BlockIP=<saniye> --> IP adresini oyun portlarında engeller, SERV.BLOCKIP gibi (f_onserver_blockip
                                 çağrılır). ClassicUO Web'in proxy'si hiç engellenmez. API etkilenmez. Mobil ve
                                 paylaşılan (CGNAT) adresleri aynı anda çok oyuncu kullanır: süre kısa tutulur.
      LOCAL.BlockAccount=1   --> hesabı engeller, ACCOUNT <ad> BLOCK 1 gibi (f_onaccount_block çağrılır)
      LOCAL.Disconnect=1     --> bağlantıyı keser. Olayların çoğu zaten keser; bağlantının sürdüğü yerde işe yarar:
                                 bütünlük bulguları, kalp atışı olayları, girdi soruları, LoginChain=1, raporsuz
                                 client. f_onclient_build'de etkisi yok (API isteğinin oyun bağlantısı yok).
      RETURN 1               --> LOCAL.Disconnect=1 ile aynı (17-12-2026; eski sunucu yok sayar), öteki client
                                 fonksiyonlarının "RETURN 1 reddeder"i gibi. Fonksiyon orada biter: LOCAL.BlockIP ve
                                 LOCAL.BlockAccount ondan önce yazılır. Başka dönüş değeri kullanılmaz.
    Dürüst oyuncu kesin olmayan nedenleri üretir ve hep aynı nedeni; protokolü kurcalayan kesin olanları ve kısa
    sürede birbirinden farklı çok nedeni. Bir kurala göre engellemeden önce log'u birkaç gün izleyin. Örnekler
    (fonksiyonun içine yazılacağı gibi):
      IF (<dLOCAL.Definites> >= 3)
          // bu adresten TamperMemory içinde üç kesin deneme: oyun portlarına bir saat kapalı
          LOCAL.BlockIP=3600
      ENDIF
      IF (<dLOCAL.Definite>) && !(<ISEMPTY <LOCAL.Account>>)
          SERV.LOG tamper: account <LOCAL.Account>, <LOCAL.Reason>, IP <LOCAL.IP>, device <LOCAL.Device>
      ENDIF
```

## f_onclient_packetmap

```
EN: 56TX. Called when a packet-mapped connection (PacketMap 1 or 2 in sphere.ini, SessionCrypt protocol 3,
    docs/ClientApi.md section 29) is closed because of a sender that does not know the map. The connection is always
    closed: the rest of the stream can't be read. A packet with a wrong length from a client that knows the map calls
    f_onclient_badpacket instead.
    Variables:
      SRC, ARGO     --> client
      ARGN1         --> reason: 1 number not on the map (trap), 2 bad frame length, 3 data before the proof record (no
                        map), 4 the launch token of the proof record can't be opened
      ARGN2         --> decoded packet number (for 1 and 2; 0x0100 and up is a trap)
      ARGN3         --> body length (for 1 and 2), length of the data without a map (for 3)
      LOCAL.Reason  --> Trap, Length, NoMap, Token (all definite but Token: the server key may have changed)
      LOCAL.IP      --> IP address
      LOCAL.Account --> account name (empty before the login packet)
    and the other common variables and decisions of the tamper events (above).
TR: 56TX. Paket haritalı bağlantı (sphere.ini'de PacketMap 1 ya da 2, SessionCrypt sürüm 3, docs/ClientApi.md Bölüm
    29) haritayı bilmeyen bir gönderici yüzünden kesilirken çağrılır. Bağlantı her durumda kesilir: akışın devamı
    okunamaz. Haritayı bilen bir client'ın gönderdiği paketin uzunluğu tutmazsa bu değil f_onclient_badpacket çağrılır.
    Değişkenler:
      SRC, ARGO     --> client
      ARGN1         --> neden: 1 haritada olmayan numara (tuzak), 2 çerçevenin uzunluğu bozuk, 3 kanıt kaydından önce
                        veri (harita yok), 4 kanıt kaydının açılış jetonu açılmıyor
      ARGN2         --> çözülen paket numarası (1 ve 2'de; 0x0100 ve üstü tuzak)
      ARGN3         --> gövdenin uzunluğu (1 ve 2'de), haritasız verinin uzunluğu (3'te)
      LOCAL.Reason  --> Trap, Length, NoMap, Token (Token dışında hepsi kesin: sunucunun anahtarı değişmiş olabilir)
      LOCAL.IP      --> IP adresi
      LOCAL.Account --> hesap adı (giriş paketinden önce boş)
    ve kurcalama olaylarının öteki ortak değişkenleri ve kararları (yukarıda).
```

## f_onclient_sessioncrypt

```
EN: 56TX. Tamper event of the session encryption (SessionCrypt 1 or 2 in sphere.ini): a handshake that is refused, a
    record that can't be opened, or (SessionCrypt=2) a client without session encryption. The connection is closed.
    Variables:
      SRC, ARGO    --> client
      ARGS         --> reason (as LOCAL.Reason)
      ARGN1, ARGN2 --> Garbage: first byte and length of the data; Unprocessed: number of bytes; HelloReplay: ARGN1
                       seconds since the same handshake was first accepted; otherwise 0
      LOCAL.Text   --> the explanation written to the log (may be empty)
      LOCAL.Reason --> definite:
                         BadPublicKey  the key in the handshake is not a point on the curve (a made-up handshake)
                         HelloReplay   a handshake the server already accepted was sent again: recorded from the
                                       network and replayed (the TX client makes a new key for every connection).
                                       The server doesn't answer it. Remembered for SessionCryptReplay minutes
                                       (sphere.ini, default 1440; 0 turns it off)
                         BadTag        the record can't be verified: altered, reordered, replayed, or sealed by
                                       someone who doesn't have the session keys
                         BadLength     the record has an invalid length
                         Exhausted     the record counter ran out
                       not definite:
                         BadVersion      unknown protocol version (a newer or broken client)
                         NeedsPacketMap  PacketMap=2 and the client offers protocol 1 or 2 (an old TX client)
                         Unprocessed     the record was fine, the packet in it could not be processed
                         NoSession       SessionCrypt=2 and a client without session encryption (another client
                                         program; it gets login error 21)
                         Garbage         SessionCrypt=2 and a few bytes that are no handshake (a scanner, a probe)
    and the common variables and decisions of the tamper events (above f_onclient_packetmap).
TR: 56TX. Oturum şifrelemesinin (sphere.ini'de SessionCrypt 1 ya da 2) kurcalama olayı: reddedilen el sıkışması,
    açılamayan kayıt ya da (SessionCrypt=2) oturum şifrelemesiz client. Bağlantı kesilir.
    Değişkenler:
      SRC, ARGO    --> client
      ARGS         --> neden (LOCAL.Reason gibi)
      ARGN1, ARGN2 --> Garbage: verinin ilk byte'ı ve uzunluğu; Unprocessed: byte sayısı; HelloReplay: ARGN1 aynı el
                       sıkışmasının ilk kabulünden bu yana saniye; ötekilerde 0
      LOCAL.Text   --> log'a yazılan açıklama (boş olabilir)
      LOCAL.Reason --> kesin:
                         BadPublicKey  el sıkışmasındaki anahtar eğrinin üstünde değil (uydurma el sıkışması)
                         HelloReplay   sunucunun daha önce kabul ettiği bir el sıkışması yeniden gönderildi: ağdan
                                       kaydedilmiş (TX client'ı her bağlantıda yeni bir anahtar üretir). Sunucu cevap
                                       vermez. SessionCryptReplay dakika boyunca hatırlanır (sphere.ini, varsayılan
                                       1440; 0 kapatır)
                         BadTag        kayıt doğrulanamıyor: değiştirilmiş, sırası değişmiş, tekrar gönderilmiş ya da
                                       oturumun anahtarları olmayan biri mühürlemiş
                         BadLength     kaydın uzunluğu geçersiz
                         Exhausted     kayıt sayacı tükendi
                       kesin değil:
                         BadVersion      bilinmeyen protokol sürümü (daha yeni ya da bozuk client)
                         NeedsPacketMap  PacketMap=2 ve client protokol 1 ya da 2 öneriyor (eski TX client'ı)
                         Unprocessed     kayıt sağlam, içindeki paket işlenemedi
                         NoSession       SessionCrypt=2 ve oturum şifrelemesiz client (başka bir client programı;
                                         giriş hatası 21 alır)
                         Garbage         SessionCrypt=2 ve el sıkışması olmayan birkaç byte (tarayıcı, deneme)
    ve kurcalama olaylarının ortak değişkenleri ve kararları (f_onclient_packetmap'in üstünde).
```

## f_onclient_loginchain

```
EN: 56TX. Tamper event of the login chain (LoginChain 1 or 2 in sphere.ini, docs/ClientApi.md section 14.8): a step
    of the chain was not proven, or the proof record itself is wrong. Accounts with LOGINCHAINEXEMPT are not reported.
    Variables:
      SRC, ARGO     --> client
      ARGS          --> reason (as LOCAL.Reason)
      ARGN1         --> step: 1 login server, 2 game server; 0 when the proof record itself is wrong
      ARGN2         --> 1 the login is refused (LoginChain=2), 0 it goes on (LoginChain=1)
      LOCAL.Refused --> as ARGN2
      LOCAL.Text    --> the explanation written to the log
      LOCAL.Reason  --> definite: BadProof (the proof does not belong to this connection), BadTransferProof, BadStep,
                        WrongStep (the proof of the other step), Malformed (the record is malformed), Twice (a second
                        proof record, or one after the login packet)
                        not definite: NoProof (no proof record: the client could not reach the API, or is old),
                        Protocol1, BadVersion, BadToken (the launch token can't be opened: the server key changed),
                        Expired, Future (clock), IpDiffers (LoginChainIp=2), NoTransfer, TransferLaunch,
                        NoTransferProof
    and the common variables and decisions of the tamper events (above f_onclient_packetmap). With LoginChain=1
    LOCAL.Disconnect=1 or RETURN 1 refuses the login.
TR: 56TX. Giriş zincirinin (sphere.ini'de LoginChain 1 ya da 2, docs/ClientApi.md Bölüm 14.8) kurcalama olayı:
    zincirin bir adımı kanıtlanmadı ya da kanıt kaydının kendisi yanlış. LOGINCHAINEXEMPT'li hesaplar bildirilmez.
    Değişkenler:
      SRC, ARGO     --> client
      ARGS          --> neden (LOCAL.Reason gibi)
      ARGN1         --> adım: 1 giriş sunucusu, 2 oyun sunucusu; kanıt kaydının kendisi yanlışsa 0
      ARGN2         --> 1 giriş reddedildi (LoginChain=2), 0 sürüyor (LoginChain=1)
      LOCAL.Refused --> ARGN2 gibi
      LOCAL.Text    --> log'a yazılan açıklama
      LOCAL.Reason  --> kesin: BadProof (kanıt bu bağlantının değil), BadTransferProof, BadStep, WrongStep (öteki
                        adımın kanıtı), Malformed (kayıt bozuk), Twice (ikinci kanıt kaydı ya da giriş paketinden
                        sonra gelen)
                        kesin değil: NoProof (kanıt kaydı yok: client API'ye ulaşamadı ya da eski), Protocol1,
                        BadVersion, BadToken (açılış jetonu açılmıyor: sunucunun anahtarı değişti), Expired, Future
                        (saat), IpDiffers (LoginChainIp=2), NoTransfer, TransferLaunch, NoTransferProof
    ve kurcalama olaylarının ortak değişkenleri ve kararları (f_onclient_packetmap'in üstünde). LoginChain=1'de
    LOCAL.Disconnect=1 ya da RETURN 1 girişi reddeder.
```

## f_onclient_charlistgate

```
EN: 56TX. Tamper event of the character list checks (docs/ClientApi.md section 19): the client's report, the pin
    and the two-factor code on the character list.
    Variables:
      SRC, ARGO    --> client (on the character list, no character yet)
      ARGS         --> reason (as LOCAL.Reason)
      ARGN1, ARGN2 --> PinLimit and TotpLimit: wrong tries and the limit (PinMaxTries, TotpMaxTries); TotpLocked:
                       minutes left; otherwise 0
      LOCAL.Text   --> the explanation written to the log (may be empty)
      LOCAL.Reason --> definite: BadReport (the client report is malformed; the connection is closed)
                       not definite: NoReport (ClientReport=2 and the client sent no report; once per connection.
                       The connection goes on, but no character can be played, created or deleted),
                       PinLimit (too many wrong pins, the connection is closed), TotpLimit (too many wrong two-factor
                       codes: the codes are locked and the connection is closed), TotpLocked (a code while locked),
                       DeviceToken (the device token in the report belongs to another account or device: it was
                       copied. The token is deleted on the client and the two-factor code is asked; section 19.9.
                       An expired token, one sealed with another key or one older than the account's two-factor
                       setup is only refused, without an event. The TX client does not send its token when the
                       device id changed, so an honest player does not cause this event), ReconnectToken (the
                       reconnect token in the report belongs to another account or device: it was copied. The pin
                       and the two-factor code are asked as usual; section 43. An expired token, one sealed with
                       another key or one issued before the pin or the two-factor setup changed is only refused,
                       without an event)
    and the common variables and decisions of the tamper events (above f_onclient_packetmap).
    Example:
      IF (STRCMP(<ARGS>,DeviceToken) == 0)
          // a copied device token: the code was asked anyway. Note it for the staff
          SERV.LOG device token: account <LOCAL.Account>, device <LOCAL.Device>, IP <LOCAL.IP>
      ENDIF
TR: 56TX. Karakter listesinin denetimlerinin (docs/ClientApi.md Bölüm 19) kurcalama olayı: client'ın raporu, pin ve
    karakter listesindeki iki adımlı kod.
    Değişkenler:
      SRC, ARGO    --> client (karakter listesinde, henüz karakter yok)
      ARGS         --> neden (LOCAL.Reason gibi)
      ARGN1, ARGN2 --> PinLimit ve TotpLimit: yanlış deneme sayısı ve sınırı (PinMaxTries, TotpMaxTries); TotpLocked:
                       kalan dakika; ötekilerde 0
      LOCAL.Text   --> log'a yazılan açıklama (boş olabilir)
      LOCAL.Reason --> kesin: BadReport (client'ın raporu bozuk; bağlantı kesilir)
                       kesin değil: NoReport (ClientReport=2 ve client rapor göndermedi; bağlantı başına bir kez.
                       Bağlantı sürer ama karakter oynanamaz, yaratılamaz, silinemez), PinLimit (çok fazla yanlış
                       pin, bağlantı kesilir), TotpLimit (çok fazla yanlış iki adımlı kod: kodlar kilitlenir ve
                       bağlantı kesilir), TotpLocked (kilitliyken kod), DeviceToken (raporla gelen cihaz jetonu
                       başka bir hesabın ya da cihazın: kopyalanmış. Jeton client'ta sildirilir, iki adımlı kod
                       sorulur; Bölüm 19.9. Süresi dolan, başka anahtarla mühürlenen ya da hesabın iki adımlı
                       doğrulaması yeniden kurulmuş jeton sadece reddedilir, olay çıkmaz. TX client'ı cihaz kimliği
                       değişince jetonunu göndermez: dürüst oyuncu bu olayı üretmez), ReconnectToken (raporla gelen
                       yeniden giriş jetonu başka bir hesabın ya da cihazın: kopyalanmış. Pin ve iki adımlı kod her
                       zamanki gibi sorulur; Bölüm 43. Süresi dolan, başka anahtarla mühürlenen ya da pin ya da iki
                       adımlı doğrulama değişmeden önce verilmiş jeton sadece reddedilir, olay çıkmaz)
    ve kurcalama olaylarının ortak değişkenleri ve kararları (f_onclient_packetmap'in üstünde).
    Örnek:
      IF (STRCMP(<ARGS>,DeviceToken) == 0)
          // kopyalanmış cihaz jetonu: kod yine soruldu. Ekibe not düşülür
          SERV.LOG device token: account <LOCAL.Account>, device <LOCAL.Device>, IP <LOCAL.IP>
      ENDIF
```

## f_onclient_build

```
EN: 56TX. Tamper event of the build proof (ClientBuild 1 or 2 in sphereApi.ini, docs/ClientApi.md section 20): a
    launch notice, account request or profile request came to the API without a valid proof of the client's build.
    There is no client: the function runs on the server, a moment after the request.
    Variables:
      ARGS          --> reason (as LOCAL.Reason)
      ARGN1         --> 1 the request was refused (ClientBuild=2), 0 it was only logged (ClientBuild=1)
      LOCAL.Refused --> as ARGN1
      LOCAL.Request --> launch, account or profile
      LOCAL.Build   --> build id the client named (empty: none)
      LOCAL.Account --> account of the launch notice (empty for the other requests and before the player typed it)
      LOCAL.Device  --> device id of the launch notice (empty for the other requests)
      LOCAL.Reason  --> definite: BadProof (the proof does not match the build's key), Malformed
                        not definite: Missing (no proof: not the TX client, or a Debug build), Unknown (a build the
                        server does not know yet), Expired (an old build: the player has not updated), Disabled
    and the common variables and decisions of the tamper events (above f_onclient_packetmap). LOCAL.Disconnect and
    RETURN 1 have no effect; LOCAL.BlockIP blocks the address on the game ports, not on the API.
TR: 56TX. Derleme kanıtının (sphereApi.ini'de ClientBuild 1 ya da 2, docs/ClientApi.md Bölüm 20) kurcalama olayı:
    API'ye client'ın derlemesinin geçerli kanıtı olmadan açılış bildirimi, hesap isteği ya da profil isteği geldi.
    Client yok: fonksiyon sunucunun üzerinde, istekten bir an sonra çalışır.
    Değişkenler:
      ARGS          --> neden (LOCAL.Reason gibi)
      ARGN1         --> 1 istek reddedildi (ClientBuild=2), 0 sadece log'a yazıldı (ClientBuild=1)
      LOCAL.Refused --> ARGN1 gibi
      LOCAL.Request --> launch, account ya da profile
      LOCAL.Build   --> client'ın söylediği derleme kimliği (boş: yok)
      LOCAL.Account --> açılış bildirimindeki hesap (öteki isteklerde ve oyuncu yazmadan önce boş)
      LOCAL.Device  --> açılış bildirimindeki cihaz kimliği (öteki isteklerde boş)
      LOCAL.Reason  --> kesin: BadProof (kanıt derlemenin anahtarına uymuyor), Malformed
                        kesin değil: Missing (kanıt yok: TX client'ı değil ya da Debug derlemesi), Unknown (sunucunun
                        henüz tanımadığı derleme), Expired (eski derleme: oyuncu güncellememiş), Disabled
    ve kurcalama olaylarının ortak değişkenleri ve kararları (f_onclient_packetmap'in üstünde). LOCAL.Disconnect'in
    ve RETURN 1'in etkisi yok; LOCAL.BlockIP adresi oyun portlarında engeller, API'de değil.
```

## f_onclient_integrity

```
EN: 56TX. Called for every finding the TX client reports about its own process (0xBF.0x273B, docs/ClientApi.md
    section 33): right after its report on the character list, and later in game when a new finding appears. The
    client decides nothing and never closes itself: the script decides. Each finding is also written to the log (a
    warning) and the audit record (cheat.integrity). At most 16 findings in a packet and 64 on a connection are read.
    The findings are the client's own word: a modified client can stay silent, so no finding proves nothing.
    Variables:
      SRC, ARGO          --> client (may still be on the character list, with no character)
      ARGS               --> kind (as LOCAL.Reason): Debugger, Module, ManualMap, CodePatch, Hook, Preload,
                             Environment, Unknown (a kind of a newer client)
      ARGN1              --> number of the kind: 1 Debugger, 2 Module, 3 ManualMap, 4 CodePatch, 5 Hook, 6 Preload,
                             7 Environment
      ARGN2              --> flags: 1 signed, 2 in the client's folder, 64 development (Debug) build of the client
      LOCAL.Signed, LOCAL.ClientFolder, LOCAL.Development --> those flags as 0 or 1
      LOCAL.Detail       --> Debugger: how it was seen (IsDebuggerPresent, RemoteDebugger, DebugPort, DebugObject,
                             DebugFlags, HiddenDebugger, HardwareBreakpoint, Traced, or the old anticheat's name for
                             it). HiddenDebugger: the kernel says the process is being debugged but the process's
                             own flag was cleared (the debugger hides itself)
                             Module: <category>\<file>, a library loaded into the client that is neither the
                             client's nor signed; category client, programfiles, appdata, temp, system or other
                             ManualMap: size of executable memory with a program header that no file backs
                             CodePatch: <section>+0x<offset>, a page of the client's own code changed after startup
                             Hook: <library>!<function> whose first bytes jump elsewhere: a network function
                             (ws2_32!WSASend...) or a system function the debugger checks call
                             (ntdll!NtQueryInformationProcess, kernelbase!IsDebuggerPresent...), or a time function
                             a speed hack hooks (kernelbase!GetTickCount64, kernelbase!QueryPerformanceCounter,
                             ntdll!NtDelayExecution, winmm!timeGetTime; before TX plan 4.34 the client disconnected
                             by itself)
                             Preload: libraries forced into the process (macOS, Linux)
                             Environment: the surroundings of the process. Parent:<exe> a known debugger or analysis
                             tool started the client (file name, lower case); DebugHeap the process was created
                             under a debugger; KernelDebugger a kernel debugger is enabled; TestSigning Windows is in
                             test signing mode (unsigned kernel drivers can load). Cheat Engine (before TX plan 4.33
                             the client disconnected by itself): CheatEngine:Module:<file> its library is inside the
                             client (the speed hack works so; the strongest), CheatEngine:Process:<name> it is
                             running, CheatEngine:Driver:<device> its kernel driver is loaded, CheatEngine:Window a
                             program that has a window is Cheat Engine (known by the exe's version info; since TX
                             plan 4.52 the window's title is not looked at: a renamed exe, a changed title and a
                             hidden window match too, a browser page or a folder window titled so does not; neither
                             the title nor the exe's name is sent). Process and Window say Cheat Engine is open,
                             not that it is attached to the client; a Cheat Engine with edited version info or
                             built under another name is seen only by what it does (Handle:, Hook, SpeedHack:).
                             Blocked programs (the client's defaults and [BLOCKEDPROGRAM];
                             before TX plan 4.34 the client disconnected by itself): BlockedProgram:<exe> a process
                             that matches a rule runs (the rule's file name), BlockedWindow:<title> a visible window
                             matches a rule's title and its program is the rule's program (since TX plan 4.52: the
                             exe's name or version info carries the title, or the exe has no name in its version
                             info; a folder or a browser tab titled so does not count; the rule's title is sent,
                             not the window's). Speed hack (TX plan 4.35;
                             before it the client warned at 2 and disconnected at 5): SpeedHack:2 and SpeedHack:5
                             the game clock ran faster than the kernel clock in that many 3 second windows; sent
                             again on every new game connection. Autoclicker (TX plan 4.39; before it the client
                             blocked the click and disconnected): AutoClicker:SPEED_AUTOCLICKER (release to press
                             under 25 ms), AutoClicker:ROBOTIC_TIMING (clicks under 40 ms apart with under 15 ms
                             deviation), AutoClicker:PIXEL_PERFECT (fast clicks on the same pixel),
                             AutoClicker:INSTANT_RELEASE (held under 8 ms); a gaming mouse's own rapid fire button
                             is reported too; sent again on every new game connection. Handles (TX plan 4.46,
                             Windows): Handle:<rights>:<category>\<exe> a program kept a handle to the client's
                             process open over two scans. Rights are letters, in this order: R read memory, W write
                             memory (or protect and allocate it), T create a thread, D duplicate handles (it can
                             copy the client's own handle and get every right), P the program is the one that
                             started the client (a launcher, a shell or an IDE holds RWTDP). Category as in Module
                             (never system: programs in the Windows folder are not reported), exe in lower case;
                             LOCAL.Sha256 is the hash of the exe, LOCAL.Signed whether it is signed. Antivirus, a
                             screen recorder or an overlay and a launcher hold such handles too; a tool that reads
                             through a kernel driver holds none. Rules: Handle:*W*:* can write memory,
                             Handle:*T*:* can create a thread, Handle:R:* can only read, Handle:*:temp* runs from
                             a temporary folder. STRMATCH ignores case: keep the ':*' after the letter, or
                             Handle:*W* also matches a 'w' in the name. A name is easy to change: what identifies
                             a known tool is its hash
                             Control characters, commas and quotes are replaced by '?'.
      LOCAL.Sha256       --> SHA-256 of the file (hex), empty when there is none
      LOCAL.Definite     --> 1 for CodePatch and ManualMap, and for Debugger unless it is a development build;
                             0 for Module, Preload, Hook, Environment and Unknown: overlays, antivirus and input
                             software load libraries too, proxy or ping tools (Proxifier, Sandboxie) hook the network
                             functions, antivirus hooks the system functions, and test signing or a kernel debugger
                             is also on at a driver developer's machine
    and the common variables and decisions of the tamper events (above f_onclient_packetmap). RETURN 1 (or
    LOCAL.Disconnect=1) closes the connection; the findings after it in the same packet are not read.
    Example:
      IF (<dARGN1> == 4)
          // the client's own code was patched: out, and the account waits for a GM (set before RETURN 1)
          LOCAL.BlockAccount=1
          RETURN 1
      ELIF (<dARGN1> == 5)
          // a hooked network function: a packet tool, or a proxy or ping tool. Only note it for the staff
          SERV.LOG integrity: account <LOCAL.Account>, hook <LOCAL.Detail>, IP <LOCAL.IP>
      ELIF (<dARGN1> == 7) && (STRMATCH(CheatEngine:Module:*,<LOCAL.Detail>))
          // Cheat Engine inside the client (its speed hack): out, as the client itself did before
          RETURN 1
      ELIF (<dARGN1> == 7) && (STRMATCH(Handle:*W*:*,<LOCAL.Detail>)) && !(<LOCAL.Signed>)
          // an unsigned program that can write the client's memory: note it with its hash, decide after watching
          SERV.LOG integrity: account <LOCAL.Account>, <LOCAL.Detail>, SHA-256 <LOCAL.Sha256>, IP <LOCAL.IP>
      ENDIF
TR: 56TX. TX client'ının kendi süreci hakkında bildirdiği her bulgu için çağrılır (0xBF.0x273B, docs/ClientApi.md
    Bölüm 33): karakter listesinde raporunun hemen arkasından, sonra oyunda yeni bir bulgu çıkınca. Client hiçbir şeye
    karar vermez ve kendini kapatmaz: kararı script verir. Her bulgu log'a (uyarı) ve olay kaydına (cheat.integrity)
    da yazılır. Bir pakette en çok 16, bir bağlantıda en çok 64 bulgu okunur. Bulgular client'ın kendi beyanıdır:
    değiştirilmiş client susabilir, yani bulgu olmaması bir şeyi kanıtlamaz.
    Değişkenler:
      SRC, ARGO          --> client (hâlâ karakter listesinde olabilir, karakteri yok)
      ARGS               --> tür (LOCAL.Reason gibi): Debugger, Module, ManualMap, CodePatch, Hook, Preload,
                             Environment, Unknown (client'ın yeni bir türü)
      ARGN1              --> türün numarası: 1 Debugger, 2 Module, 3 ManualMap, 4 CodePatch, 5 Hook, 6 Preload,
                             7 Environment
      ARGN2              --> bayraklar: 1 imzalı, 2 client'ın klasöründe, 64 client'ın geliştirme (Debug) derlemesi
      LOCAL.Signed, LOCAL.ClientFolder, LOCAL.Development --> o bayraklar, 0 ya da 1
      LOCAL.Detail       --> Debugger: nasıl görüldüğü (IsDebuggerPresent, RemoteDebugger, DebugPort, DebugObject,
                             DebugFlags, HiddenDebugger, HardwareBreakpoint, Traced ya da eski anticheat'in verdiği
                             ad). HiddenDebugger: çekirdek sürecin debug edildiğini söylüyor ama sürecin kendi
                             bayrağı silinmiş (debugger gizleniyor)
                             Module: <kategori>\<dosya>, client'a yüklenmiş, client'ın olmayan ve imzasız kütüphane;
                             kategori client, programfiles, appdata, temp, system ya da other
                             ManualMap: arkasında dosya olmayan, program başlıklı çalıştırılabilir belleğin boyu
                             CodePatch: <bölüm>+0x<konum>, client'ın kendi kodunun açılıştan sonra değişen sayfası
                             Hook: ilk byte'ları başka yere atlayan <kütüphane>!<fonksiyon>: ağ fonksiyonu
                             (ws2_32!WSASend...) ya da debugger denetimlerinin çağırdığı sistem fonksiyonu
                             (ntdll!NtQueryInformationProcess, kernelbase!IsDebuggerPresent...) ya da hız hilesinin
                             kancaladığı zaman fonksiyonu (kernelbase!GetTickCount64,
                             kernelbase!QueryPerformanceCounter, ntdll!NtDelayExecution, winmm!timeGetTime; TX planı
                             4.34'ten önce client bağlantıyı kendisi keserdi)
                             Preload: sürece zorla yüklenen kütüphaneler (macOS, Linux)
                             Environment: sürecin ortamı. Parent:<exe> client'ı bilinen bir debugger ya da analiz
                             aracı açtı (dosya adı, küçük harfle); DebugHeap süreç debugger altında yaratıldı;
                             KernelDebugger çekirdek debugger'ı açık; TestSigning Windows test imzası kipinde
                             (imzasız çekirdek sürücüsü yüklenebilir). Cheat Engine (TX planı 4.33'ten önce client
                             bağlantıyı kendisi keserdi): CheatEngine:Module:<dosya> kütüphanesi client'ın içinde
                             (hız hilesi böyle çalışır; en güçlüsü), CheatEngine:Process:<ad> çalışıyor,
                             CheatEngine:Driver:<aygıt> çekirdek sürücüsü yüklü, CheatEngine:Window penceresi olan
                             bir program Cheat Engine (exe'nin sürüm bilgisinden tanınır; TX planı 4.52'den beri
                             pencerenin başlığına bakılmaz: adı değiştirilmiş exe, başlığı değiştirilmiş ve
                             gizlenmiş pencere de tutar, o başlıklı tarayıcı sayfası ya da klasör penceresi
                             tutmaz; başlık ve exe'nin adı gönderilmez). Process ve Window Cheat Engine'in açık
                             olduğunu söyler, client'a bağlandığını değil; sürüm bilgisi değiştirilmiş ya da başka
                             adla derlenmiş Cheat Engine sadece yaptığından görülür (Handle:, Hook, SpeedHack:).
                             Yasaklı programlar (client'ın varsayılanları ve
                             [BLOCKEDPROGRAM]; TX planı 4.34'ten önce client bağlantıyı kendisi keserdi):
                             BlockedProgram:<exe> bir kurala uyan süreç çalışıyor (kuralın dosya adı),
                             BlockedWindow:<başlık> bir kuralın başlığına uyan görünür pencere ve programı kuralın
                             programı (TX planı 4.52'den beri: başlık exe'nin adında ya da sürüm bilgisinde
                             geçer, ya da exe'nin sürüm bilgisinde ad yoktur; o başlıklı klasör ya da tarayıcı
                             sekmesi sayılmaz; kuralın başlığı gelir, pencereninki değil). Hız hilesi (TX planı
                             4.35; önce client 2'de uyarır, 5'te
                             bağlantıyı keserdi): SpeedHack:2 ve SpeedHack:5 oyunun saati o kadar 3 saniyelik
                             pencerede çekirdeğin saatinden hızlı gitti; her yeni oyun bağlantısında yeniden gelir.
                             Autoclicker (TX planı 4.39; önce client tıkı engeller ve bağlantıyı keserdi):
                             AutoClicker:SPEED_AUTOCLICKER (bırakmadan basmaya 25 ms'den kısa),
                             AutoClicker:ROBOTIC_TIMING (40 ms'den sık tıklar, sapma 15 ms'den az),
                             AutoClicker:PIXEL_PERFECT (hızlı tıklar aynı pikselde), AutoClicker:INSTANT_RELEASE
                             (8 ms'den kısa basılı tutma); oyun faresinin kendi hızlı tık tuşu da bildirilir; her
                             yeni oyun bağlantısında yeniden gelir. Handle'lar (TX planı 4.46, Windows):
                             Handle:<haklar>:<kategori>\<exe> bir program client'ın sürecine açtığı handle'ı üst
                             üste iki taramada da tutuyor. Haklar harflerle, bu sırayla: R bellek okuma, W bellek
                             yazma (ya da koruma değiştirme, yer ayırma), T thread açma, D handle kopyalama
                             (client'ın kendi handle'ını kopyalayıp bütün hakları alabilir), P program client'ı
                             açan süreç (launcher, komut satırı ya da IDE RWTDP tutar). Kategori Module'deki gibi
                             (system gelmez: Windows klasöründeki programlar bildirilmez), exe küçük harfle;
                             LOCAL.Sha256 exe'nin özeti, LOCAL.Signed imzalı olup olmadığı. Antivirüs, ekran
                             kaydedici ya da overlay ve launcher da böyle handle tutar; çekirdek sürücüsüyle
                             okuyan araç handle tutmaz. Kurallar: Handle:*W*:* belleğe yazabilen, Handle:*T*:*
                             thread açabilen, Handle:R:* sadece okuyabilen, Handle:*:temp* geçici klasörden
                             çalışan. STRMATCH büyük-küçük harf ayırmaz: harften sonraki ':*' unutulmaz, yoksa
                             Handle:*W* addaki 'w'ye de uyar. Ad kolay değişir: bilinen bir aracı tanıtan özetidir
                             Kontrol karakteri, virgül ve tırnak yerine '?'.
      LOCAL.Sha256       --> dosyanın SHA-256'sı (hex), yoksa boş
      LOCAL.Definite     --> CodePatch ve ManualMap'te 1; Debugger'da geliştirme derlemesi değilse 1; Module,
                             Preload, Hook, Environment ve Unknown'da 0: overlay, antivirüs, fare ve klavye yazılımı
                             da kütüphane yükler, proxy ve ping araçları (Proxifier, Sandboxie) ağ fonksiyonlarına,
                             antivirüs sistem fonksiyonlarına kanca atar, test imzası ve çekirdek debugger'ı sürücü
                             geliştirenin makinesinde de açıktır
    ve kurcalama olaylarının ortak değişkenleri ve kararları (f_onclient_packetmap'in üstünde). RETURN 1 (ya da
    LOCAL.Disconnect=1) bağlantıyı keser; aynı paketteki sonraki bulgular okunmaz.
    Örnek:
      IF (<dARGN1> == 4)
          // client'ın kendi kodu yamalanmış: bağlantı kesilir, hesap bir GM'i bekler (RETURN 1'den önce yazılır)
          LOCAL.BlockAccount=1
          RETURN 1
      ELIF (<dARGN1> == 5)
          // kancalı ağ fonksiyonu: paket aracı da olabilir, proxy ya da ping aracı da. Sadece staff için not
          SERV.LOG integrity: account <LOCAL.Account>, hook <LOCAL.Detail>, IP <LOCAL.IP>
      ELIF (<dARGN1> == 7) && (STRMATCH(CheatEngine:Module:*,<LOCAL.Detail>))
          // Cheat Engine client'ın içinde (hız hilesi): client'ın eskiden kendisi yaptığı gibi bağlantı kesilir
          RETURN 1
      ELIF (<dARGN1> == 7) && (STRMATCH(Handle:*W*:*,<LOCAL.Detail>)) && !(<LOCAL.Signed>)
          // client'ın belleğine yazabilen imzasız program: özetiyle not edilir, karar log izlendikten sonra
          SERV.LOG integrity: account <LOCAL.Account>, <LOCAL.Detail>, SHA-256 <LOCAL.Sha256>, IP <LOCAL.IP>
      ENDIF
```

## f_onclient_heartbeat

```
EN: 56TX. The heartbeat of the TX client's integrity scan (0xBF.0x273C, docs/ClientApi.md section 34; sphere.ini:
    IntegrityHeartbeat, IntegrityHeartbeatTimeout, IntegrityAttest). The client sends the counter of its scan even
    when it found nothing: first on the character list, then once a minute, from the same thread as its other
    packets. This function is called when the heartbeat stops, or its counter stops or goes back: somebody silenced
    the scan (removed its timer, froze its thread, filtered its packets). The Windows client also adds a proof made
    with a secret that only the native library of its own build holds (section 34.8): the function is called when
    that proof does not verify, or does not come on a connection where it is expected. Each event is also written
    to the log (a warning) and the audit record (cheat.heartbeat). The server blocks nobody by itself. A frozen
    client or a stalled connection sends no packet at all and is never reported. At most 32 events on a connection.
    Variables:
      SRC, ARGO          --> client (may still be on the character list, with no character)
      ARGS               --> reason (as LOCAL.Reason):
                             Silent: the heartbeat stopped but the client keeps sending packets. Not definite.
                             Stalled: the heartbeat arrives but the scan counter does not move (the scan thread is
                             stopped). Not definite.
                             Regressed: the scan counter went back. Definite: the real client never does this.
                             Missing: a client that sent its report never sent a heartbeat (IntegrityHeartbeat=2 only:
                             an old client, or one with the heartbeat removed; once per connection). Not definite.
                             BadAttest: the native proof in the heartbeat does not verify (the library was replaced,
                             or the heartbeat is sent from outside the client). Definite: the real client never
                             does this.
                             NoAttest: the build has a proof but the client sends none. Not definite, once per
                             connection (with LOCAL.NativeMismatch 1 it can be an update that stopped half way).
      ARGN1              --> seconds (as LOCAL.Seconds): since the last heartbeat (Silent), since the report (Missing),
                             since the counter last moved (Stalled); 0 for Regressed, BadAttest and NoAttest
      ARGN2              --> the scan counter the client reported last (as LOCAL.Scans)
      LOCAL.Previous     --> the counter before it went back (Regressed)
      LOCAL.Age          --> seconds since the client's last scan, as of its last heartbeat
      LOCAL.Interval     --> the heartbeat interval the client announced, seconds (0 for Missing)
      LOCAL.ScanFailed, LOCAL.Development --> flags of the last heartbeat: the last scan failed, development build
      LOCAL.Attest       --> the native proof of the last heartbeat: 0 not expected (Mac build, old build,
                             IntegrityAttest=0), 1 valid, 2 missing, 3 wrong. Set on the events of every reason
      LOCAL.NativeMismatch --> 1: the client reported that its native library does not belong to its build
      LOCAL.Definite     --> 1 for Regressed and BadAttest, 0 for the others
    and the common variables and decisions of the tamper events (above f_onclient_packetmap); LOCAL.Count is the
    number of heartbeat events of this IP address. RETURN 1 (or LOCAL.Disconnect=1) closes the connection.
    The heartbeat shows that the scan runs, not that it finds everything: a client modified deeply enough can keep
    the counter going. The native proof shows that the library of the client's own build answers, not what that
    library measured. Watch the log before writing a rule.
    Example:
      IF (STRCMP(<ARGS>,Regressed) == 0)
          // the scan counter went back: a faked heartbeat
          RETURN 1
      ELIF (STRCMP(<ARGS>,BadAttest) == 0)
          // the native proof is wrong: the heartbeat was not made with the library of the client's build
          RETURN 1
      ELIF (STRCMP(<ARGS>,Silent) == 0)
          // the heartbeat stopped while the client goes on playing: note it for the staff
          SERV.LOG heartbeat: account <LOCAL.Account>, silent for <dLOCAL.Seconds> seconds, IP <LOCAL.IP>
      ENDIF
TR: 56TX. TX client'ının bütünlük taramasının kalp atışı (0xBF.0x273C, docs/ClientApi.md Bölüm 34; sphere.ini:
    IntegrityHeartbeat, IntegrityHeartbeatTimeout, IntegrityAttest). Client taramasının sayacını bulgu yokken de
    gönderir: ilki karakter listesinde, sonra dakikada bir, öteki paketleriyle aynı thread'den. Kalp atışı kesilir,
    sayacı durur ya da geri giderse bu fonksiyon çağrılır: biri taramayı susturmuştur (zamanlayıcısını sökmüş,
    thread'ini dondurmuş, paketlerini ayıklamış). Windows client'ı kalp atışına, sadece kendi derlemesinin native
    kütüphanesinde duran bir sırla yapılmış kanıt da ekler (Bölüm 34.8): kanıt tutmaz ya da beklendiği bağlantıda
    gelmezse de fonksiyon çağrılır. Her olay log'a (uyarı) ve olay kaydına (cheat.heartbeat) da yazılır. Sunucu
    kendiliğinden kimseyi engellemez. Donan client ya da takılan bağlantı hiçbir paket göndermez ve bildirilmez. Bir
    bağlantıda en çok 32 olay.
    Değişkenler:
      SRC, ARGO          --> client (hâlâ karakter listesinde olabilir, karakteri yok)
      ARGS               --> neden (LOCAL.Reason gibi):
                             Silent: kalp atışı kesildi ama client paket göndermeyi sürdürüyor. Kesin değil.
                             Stalled: kalp atışı geliyor ama tarama sayacı ilerlemiyor (tarama thread'i durmuş).
                             Kesin değil.
                             Regressed: tarama sayacı geri gitti. Kesin: gerçek client bunu hiç yapmaz.
                             Missing: raporunu gönderen client hiç kalp atışı göndermedi (sadece
                             IntegrityHeartbeat=2: eski client ya da kalp atışı sökülmüş client; bağlantı başına bir
                             kez). Kesin değil.
                             BadAttest: kalp atışındaki native kanıt tutmuyor (kütüphane değiştirilmiş ya da kalp
                             atışı client'ın dışından gönderiliyor). Kesin: gerçek client bunu hiç yapmaz.
                             NoAttest: derlemesinin kanıtı var ama client göndermiyor. Kesin değil, bağlantı başına
                             bir kez (LOCAL.NativeMismatch 1 ise yarım kalmış bir güncelleme olabilir).
      ARGN1              --> saniye (LOCAL.Seconds gibi): son kalp atışından (Silent), rapordan (Missing), sayacın son
                             değişmesinden (Stalled) beri; Regressed, BadAttest ve NoAttest'te 0
      ARGN2              --> client'ın son bildirdiği tarama sayacı (LOCAL.Scans gibi)
      LOCAL.Previous     --> geri gitmeden önceki sayaç (Regressed)
      LOCAL.Age          --> son kalp atışında client'ın son taramasından beri geçen saniye
      LOCAL.Interval     --> client'ın bildirdiği kalp atışı aralığı, saniye (Missing'te 0)
      LOCAL.ScanFailed, LOCAL.Development --> son kalp atışının bayrakları: son tarama hata verdi, geliştirme derlemesi
      LOCAL.Attest       --> son kalp atışının native kanıtı: 0 beklenmiyor (Mac derlemesi, eski derleme,
                             IntegrityAttest=0), 1 tuttu, 2 gelmedi, 3 tutmadı. Her nedenin olayında dolu
      LOCAL.NativeMismatch --> 1: client native kütüphanesinin kendi derlemesine ait olmadığını bildirdi
      LOCAL.Definite     --> Regressed ve BadAttest'te 1, ötekilerde 0
    ve kurcalama olaylarının ortak değişkenleri ve kararları (f_onclient_packetmap'in üstünde); LOCAL.Count bu IP
    adresinin kalp atışı olaylarının sayısı. RETURN 1 (ya da LOCAL.Disconnect=1) bağlantıyı keser.
    Kalp atışı taramanın çalıştığını gösterir, her şeyi bulduğunu değil: yeterince derin değiştirilmiş client sayacı
    çalışır bırakabilir. Native kanıt client'ın kendi derlemesinin kütüphanesinin cevap verdiğini gösterir, o
    kütüphanenin ne ölçtüğünü değil. Kural yazmadan önce log'u izleyin.
    Örnek:
      IF (STRCMP(<ARGS>,Regressed) == 0)
          // tarama sayacı geri gitti: taklit edilmiş kalp atışı
          RETURN 1
      ELIF (STRCMP(<ARGS>,BadAttest) == 0)
          // native kanıt tutmuyor: kalp atışı client'ın derlemesinin kütüphanesiyle yapılmamış
          RETURN 1
      ELIF (STRCMP(<ARGS>,Silent) == 0)
          // client oynamayı sürdürürken kalp atışı kesildi: staff için not
          SERV.LOG heartbeat: account <LOCAL.Account>, silent for <dLOCAL.Seconds> seconds, IP <LOCAL.IP>
      ENDIF
```

## f_onclient_input

```
EN: 56TX. The TX client tells real keys and clicks from those of another program (SendInput, PostMessage, remote
    desktop, a virtual device) and asks the server what to do with them (0xBF.0x273D, docs/ClientApi.md section 35;
    sphereClient.ini: [INPUT]). It can't ask on every key: it asks once per kind on a connection, the first time it
    sees that kind in the game. The answer goes back after this function (also when the function is not defined,
    with the default) and holds for that kind for the rest of the connection: the input of a kind that does not
    pass does not reach the game. Each question is also written to the log (a warning) and the audit record
    (cheat.input). At most 16 questions on a connection.
    Holding a key down is not asked here: whether a held key repeats its macro is set in sphereClient.ini ([INPUT]
    KeyRepeat, KeyRepeatDelay).
    Variables:
      SRC, ARGO          --> client (may still be on the character list, with no character)
      ARGS               --> kind (as LOCAL.Reason):
                             Keyboard: a raw keyboard record with no device (SendInput)
                             Mouse: a raw mouse record with no device (not a touchpad)
                             Posted: a window message with no raw record (PostMessage)
                             Sent: SendMessage from another thread
                             Remote: a known remote desktop program (LOCAL.Detail is its name: rustdesk)
                             Rdp: the virtual device of Windows Remote Desktop
                             Virtual: a virtual HID device
                             Unknown: a kind of a newer client that the server does not know
      ARGN1              --> number of the kind: 1 Keyboard, 2 Mouse, 3 Posted, 4 Sent, 5 Remote, 6 Rdp, 7 Virtual
      LOCAL.Detail       --> Keyboard and Mouse: extra information with an unknown signature (extra=0x<hex>);
                             Posted: key, button or wheel; Remote: the name of the tool; may be empty for the others.
                             A control character, a comma or a quote is written as '?'.
      LOCAL.Allow        --> the decision: 1 passes, 0 does not. Starts as the opposite of BlockInjected in
                             sphereClient.ini [INPUT] (1 while the client routes of the API are closed)
      LOCAL.Definite     --> always 0: honest players produce every kind (on-screen keyboard, dictation, clipboard
                             history, key assignments of a mouse's software, remote desktop)
    and the common variables and decisions of the tamper events (above f_onclient_packetmap); LOCAL.Count is the
    number of input questions of this IP address. RETURN 1 (or LOCAL.Disconnect=1) closes the connection and no
    answer is sent: RETURN 1 does not mean "pass", LOCAL.Allow does.
    A decision that differs from the default is written to the log.
    Input made by a kernel driver or by the memory of a keyboard or mouse looks like that of the real device, and a
    modified client never asks. Watch the log for a few days before writing a rule; let the players who need it pass
    with a tag on their account.
    Example (an account with TAG.InputFree=1, set with ACCOUNT <name> TAG.InputFree 1, passes every kind; for the
    others the programs that type or click for the player are stopped and remote desktop passes):
      IF (<SERV.ACCOUNT.<LOCAL.Account>.TAG0.InputFree>)
          LOCAL.Allow=1
      ELIF (<dARGN1> >= 1) && (<dARGN1> <= 4)
          // Keyboard, Mouse, Posted, Sent: a macro tool, a bot or an auto clicker
          LOCAL.Allow=0
      ELIF (<dARGN1> == 5) || (<dARGN1> == 6)
          // Remote, Rdp: the player plays over remote desktop
          LOCAL.Allow=1
      ENDIF
TR: 56TX. TX client'ı gerçek tuş ve tıkı başka bir programınkinden (SendInput, PostMessage, uzak masaüstü, sanal
    cihaz) ayırır ve onlarla ne yapacağını sunucuya sorar (0xBF.0x273D, docs/ClientApi.md Bölüm 35; sphereClient.ini:
    [INPUT]). Her tuşta soramaz: bir bağlantıda her türü bir kez, oyunda o türü ilk gördüğünde sorar. Cevap bu
    fonksiyondan sonra gider (fonksiyon tanımlı değilse de, varsayılanla) ve o tür için bağlantının sonuna kadar
    geçerlidir: geçmeyen türün girdisi oyuna ulaşmaz. Her soru log'a (uyarı) ve olay kaydına (cheat.input) da yazılır.
    Bir bağlantıda en çok 16 soru.
    Basılı tutulan tuş burada sorulmaz: basılı tuşun makrosunu tekrarlayıp tekrarlamayacağı sphereClient.ini'de
    ([INPUT] KeyRepeat, KeyRepeatDelay).
    Değişkenler:
      SRC, ARGO          --> client (hâlâ karakter listesinde olabilir, karakteri yok)
      ARGS               --> tür (LOCAL.Reason gibi):
                             Keyboard: cihazsız ham klavye kaydı (SendInput)
                             Mouse: cihazsız ham fare kaydı (touchpad değil)
                             Posted: ham kaydı olmayan pencere mesajı (PostMessage)
                             Sent: başka thread'den SendMessage
                             Remote: bilinen bir uzak masaüstü programı (LOCAL.Detail adı: rustdesk)
                             Rdp: Windows Uzak Masaüstü'nün sanal cihazı
                             Virtual: sanal HID cihazı
                             Unknown: sunucunun bilmediği, yeni bir client'ın türü
      ARGN1              --> türün numarası: 1 Keyboard, 2 Mouse, 3 Posted, 4 Sent, 5 Remote, 6 Rdp, 7 Virtual
      LOCAL.Detail       --> Keyboard ve Mouse: imzası bilinmeyen ek bilgi (extra=0x<hex>); Posted: key, button ya da
                             wheel; Remote: aracın adı; ötekilerde boş olabilir. Kontrol karakteri, virgül ve tırnak
                             yerine '?'.
      LOCAL.Allow        --> karar: 1 geçer, 0 geçmez. Başlangıçta sphereClient.ini'deki [INPUT] BlockInjected'ın
                             tersi (API'nin client uçları kapalıyken 1)
      LOCAL.Definite     --> hep 0: dürüst oyuncu her türü üretir (ekran klavyesi, dikte, pano geçmişi, farenin
                             yazılımındaki tuş atamaları, uzak masaüstü)
    ve kurcalama olaylarının ortak değişkenleri ve kararları (f_onclient_packetmap'in üstünde); LOCAL.Count bu IP
    adresinin girdi soruları. RETURN 1 (ya da LOCAL.Disconnect=1) bağlantıyı keser, cevap gitmez: RETURN 1 "geçir"
    demek değildir, onu LOCAL.Allow söyler. Varsayılandan farklı karar log'a yazılır.
    Çekirdek sürücüsünün ya da klavyenin, farenin kendi belleğinin ürettiği girdi gerçek cihazınki gibi görünür;
    değiştirilmiş client hiç sormaz. Kural yazmadan önce log'u birkaç gün izleyin; ihtiyacı olan oyuncuyu hesabındaki
    bir etiketle geçirin.
    Örnek (TAG.InputFree=1 olan hesap, ACCOUNT <ad> TAG.InputFree 1 ile yazılır, her türü geçirir; ötekilerde oyuncu
    yerine yazan ya da tıklayan programlar durur, uzak masaüstü geçer):
      IF (<SERV.ACCOUNT.<LOCAL.Account>.TAG0.InputFree>)
          LOCAL.Allow=1
      ELIF (<dARGN1> >= 1) && (<dARGN1> <= 4)
          // Keyboard, Mouse, Posted, Sent: makro programı, bot ya da otomatik tıklayıcı
          LOCAL.Allow=0
      ELIF (<dARGN1> == 5) || (<dARGN1> == 6)
          // Remote, Rdp: oyuncu uzak masaüstünden oynuyor
          LOCAL.Allow=1
      ENDIF
```

## f_onclient_char_takeover

```
EN: 56TX. Several sessions may be open on an account (MaxConnectionsPerAccount in sphere.ini) and a TX client picked
    a character that another session is playing; asked, the player chose to drop that session (CharTakeover=1,
    0xBF.0x273E, docs/ClientApi.md section 37). Called after the pin and two-factor checks of the character list.
    After this function the session playing the character is told why, its connection is closed and the character
    moves to the new session (it leaves the world only if logging out would: ClientLinger).
    Variables:
      SRC            --> client of the new session (on the character list, with no character)
      ARGO           --> the character
      ARGN1          --> slot on the character list
      ARGN2          --> 1: the session playing the character is on the same IP address
      LOCAL.Account  --> account
      LOCAL.IP       --> IP address of the new session
      LOCAL.OtherIP  --> IP address of the session playing the character
    Return:
      0 --> taken over (default)
      1 --> refused: the client gets the "character is in the world" warning (0x53), the other session stays
    Example (only from the same IP address):
      IF (<dARGN2> == 0)
          RETURN 1
      ENDIF
TR: 56TX. Hesapta birden çok oturum açılabiliyor (sphere.ini'de MaxConnectionsPerAccount) ve bir TX client'ı başka
    bir oturumun oynadığı karakteri seçti; sorulunca oyuncu o oturumun düşürülmesini seçti (CharTakeover=1,
    0xBF.0x273E, docs/ClientApi.md Bölüm 37). Karakter listesinin pin ve iki adımlı doğrulamasından sonra çağrılır.
    Bu fonksiyondan sonra karakteri oynayan oturuma nedeni gider, bağlantısı kapanır ve karakter yeni oturuma geçer
    (dünyadan sadece oyundan çıkış çıkaracaksa çıkar: ClientLinger).
    Değişkenler:
      SRC            --> yeni oturumun client'ı (karakter listesinde, karakteri yok)
      ARGO           --> karakter
      ARGN1          --> karakter listesindeki slot
      ARGN2          --> 1: karakteri oynayan oturum aynı IP adresinden
      LOCAL.Account  --> hesap
      LOCAL.IP       --> yeni oturumun IP adresi
      LOCAL.OtherIP  --> karakteri oynayan oturumun IP adresi
    Dönüş:
      0 --> devralınır (varsayılan)
      1 --> reddedilir: client "karakter oyunda" uyarısını alır (0x53), öteki oturum düşmez
    Örnek (sadece aynı IP adresinden):
      IF (<dARGN2> == 0)
          RETURN 1
      ENDIF
```

## f_onclient_processlist

```
EN: 56TX. The TX client answered GETPROCESSLIST (docs/ClientApi.md section 48): the names of the programs that have an
    open window on the player's computer, not their window titles. A GM types .xgetprocesslist and targets the
    player; a script writes GETPROCESSLIST on the player (SRC.GETPROCESSLIST). Every question is written to the log
    and to the audit record (client.processlist). An answer that was not asked for is ignored. The list is the
    client's own word: a modified client can lie, it is no proof on its own. The client's privacy notice tells the
    players that the staff can ask for it.
    Variables:
      SRC             --> the player
      ARGS            --> names, comma separated (at most 2000 bytes)
      ARGN1           --> number of programs
      LOCAL.Requester --> UID of the character who asked, 0: the server
      The whole list stays readable until the next answer: <SRC.PROCESSLIST.COUNT>, <SRC.PROCESSLIST.0>...
    Return:
      0 --> the list is written to the staff member who asked, or to the log if the server asked (default)
      1 --> it is not written
    Example (a warning in the log for one program):
      IF (STRMATCH(*autohotkey*,<ARGS>))
          SERV.LOG <SRC.NAME> (<SRC.ACCOUNT>): AutoHotkey is open
      ENDIF
TR: 56TX. TX client'ı GETPROCESSLIST'e cevap verdi (docs/ClientApi.md Bölüm 48): oyuncunun bilgisayarında penceresi
    açık olan programların adları, pencere başlıkları değil. GM .xgetprocesslist yazıp oyuncuyu seçer; script
    oyuncuda GETPROCESSLIST yazar (SRC.GETPROCESSLIST). Her soru log'a ve olay kaydına (client.processlist) yazılır.
    Sorulmamış cevap yok sayılır. Liste client'ın sözüdür: değiştirilmiş client yalan söyleyebilir, tek başına kanıt
    değildir. Yetkilinin bunu isteyebileceğini oyuncuya client'ın gizlilik metni söyler.
    Değişkenler:
      SRC             --> oyuncu
      ARGS            --> adlar, virgülle (en çok 2000 byte)
      ARGN1           --> program sayısı
      LOCAL.Requester --> soran karakterin UID'si, 0: sunucu
      Listenin tamamı sonraki cevaba kadar okunur: <SRC.PROCESSLIST.COUNT>, <SRC.PROCESSLIST.0>...
    Dönüş:
      0 --> liste soran yetkiliye, sunucu sorduysa log'a yazılır (varsayılan)
      1 --> yazılmaz
    Örnek (bir program için log'a uyarı):
      IF (STRMATCH(*autohotkey*,<ARGS>))
          SERV.LOG <SRC.NAME> (<SRC.ACCOUNT>): AutoHotkey açık
      ENDIF
```

## f_onclient_netinfo

```
EN: 56TX. The TX client answered GETNETINFO (.xgetnetinfo; docs/ClientApi.md section 48): its connection as the
    client itself measures it. The latency measured by the server is <SRC.LATENCY>.
    Variables:
      SRC             --> the player
      ARGN1           --> ping, ms (average of the last 5)
      ARGN2           --> average ping, ms (average of the last 20)
      ARGN3           --> route of the game connection: 0 direct, 1 proxy
      LOCAL.Requester --> UID of the character who asked, 0: the server
      The others until the next answer: <SRC.NETINFO.PINGSOUT>, .PINGSIN, .BYTESIN, .BYTESOUT, .PACKETSIN,
      .PACKETSOUT (since the client connected; in and out as the client sees them)
    Return:
      0 --> written to the staff member who asked, or to the log if the server asked (default)
      1 --> not written
TR: 56TX. TX client'ı GETNETINFO'ya cevap verdi (.xgetnetinfo; docs/ClientApi.md Bölüm 48): bağlantısı, client'ın kendi
    ölçtüğüyle. Sunucunun ölçtüğü gecikme <SRC.LATENCY>.
    Değişkenler:
      SRC             --> oyuncu
      ARGN1           --> ping, ms (son 5'in ortalaması)
      ARGN2           --> ortalama ping, ms (son 20'nin ortalaması)
      ARGN3           --> oyun bağlantısının yolu: 0 doğrudan, 1 proxy
      LOCAL.Requester --> soran karakterin UID'si, 0: sunucu
      Ötekiler sonraki cevaba kadar: <SRC.NETINFO.PINGSOUT>, .PINGSIN, .BYTESIN, .BYTESOUT, .PACKETSIN, .PACKETSOUT
      (client bağlandığından beri; IN client'a gelen, OUT client'tan giden)
    Dönüş:
      0 --> soran yetkiliye, sunucu sorduysa log'a yazılır (varsayılan)
      1 --> yazılmaz
```

## f_onclient_sitestatus

```
EN: 56TX. The TX client answered GETSITESTATUS (.xgetsitestatus; docs/ClientApi.md section 48): can it reach the
    server's client API? Updates, news and the profile backup come from there; the game connection does not need it.
    Variables:
      SRC             --> the player
      ARGN1           --> HTTP status the client got (200: fine), 0: it could not reach the API
      ARGN2           --> duration of the request, ms
      LOCAL.Requester --> UID of the character who asked, 0: the server
      Until the next answer: <SRC.SITESTATUS>, <SRC.SITESTATUS.MS>
    Return:
      0 --> written to the staff member who asked, or to the log if the server asked (default)
      1 --> not written
TR: 56TX. TX client'ı GETSITESTATUS'a cevap verdi (.xgetsitestatus; docs/ClientApi.md Bölüm 48): sunucunun client
    API'sine ulaşabiliyor mu? Güncelleme, haberler ve profil yedeği oradan gelir; oyun bağlantısı ona bakmaz.
    Değişkenler:
      SRC             --> oyuncu
      ARGN1           --> client'ın aldığı HTTP kodu (200: sorun yok), 0: API'ye ulaşamadı
      ARGN2           --> isteğin süresi, ms
      LOCAL.Requester --> soran karakterin UID'si, 0: sunucu
      Sonraki cevaba kadar: <SRC.SITESTATUS>, <SRC.SITESTATUS.MS>
    Dönüş:
      0 --> soran yetkiliye, sunucu sorduysa log'a yazılır (varsayılan)
      1 --> yazılmaz
```

## f_onclient_account_create

```
EN: 56TX. Called when a player creates an account from the client's register window (ClientAccount=01 in sphere.ini,
    docs/ClientApi.md), after all the rules passed and before the account is created. The account does not exist yet.
    Variables:
      ARGS           --> name of the new account
      LOCAL.IP       --> address the request came from
      LOCAL.Email    --> e-mail address (empty: none)
      LOCAL.Language --> language of the client (tr, en...; empty: unknown)
    Return:
      0 --> allow (default)
      1 --> deny: the client shows "registration refused", no account is created
TR: 56TX. Oyuncu client'ın kayıt penceresinden hesap açınca (sphere.ini'de ClientAccount=01, docs/ClientApi.md), bütün
    kurallar geçtikten sonra ve hesap açılmadan önce çağrılır. Hesap henüz yok.
    Değişkenler:
      ARGS           --> yeni hesabın adı
      LOCAL.IP       --> isteğin geldiği adres
      LOCAL.Email    --> mail adresi (boş: yok)
      LOCAL.Language --> client'ın dili (tr, en...; boş: bilinmiyor)
    Dönüş:
      0 --> kabul (varsayılan)
      1 --> ret: client "kayıt reddedildi" gösterir, hesap açılmaz
```

## f_onclient_report

```
EN: 56TX. Called when the TX client sends its report on the character list (ClientReport=1 or 2 in sphere.ini,
    docs/ClientApi.md section 19): the plugins it loaded, the state of its anticheat, its build and how its game
    files compared with the server's signed file list at startup. The report is also written to the log (a warning
    when the files differ or were not checked with -noupdate) and the audit record (client.report). Text has control
    characters, commas and quotes replaced by '?'. The report is the client's own word: a modified client can lie.
    Variables:
      SRC                --> client (on the character list, no character yet)
      ARGS               --> build of the client
      ARGN1              --> number of plugins
      ARGN2              --> anticheat flags
      LOCAL.Account      --> account name
      LOCAL.IP           --> IP address
      LOCAL.Plugins      --> plugin file names, comma separated
      LOCAL.PluginHashes --> SHA-256 of each plugin (hex), in the same order
      LOCAL.Files        --> game files: -1 not reported (older TX client), 0 not checked (no list), 1 same as the
                             server's list, 2 different (went on with files that differ from the list), 3 not
                             checked: the player turned the check off (-noupdate)
      LOCAL.FilesChanged --> number of files that differ from the list (2)
      LOCAL.FilesNames   --> their names, comma separated (at most 32)
      LOCAL.DeviceToken  --> device token (DeviceToken in sphere.ini, section 19.9): 0 none, 1 valid (the
                             two-factor code is not asked on this device), 2 refused (expired, another key, another
                             account or device, or the two-factor setup changed: the code is asked)
      LOCAL.ReconnectToken --> reconnect token (ReconnectToken in sphere.ini, section 43): 0 none (an ordinary
                             login), 1 valid (a dropped session is resumed: the pin and the two-factor code are not
                             asked), 2 refused (expired, the setting is off, another key, another account or device,
                             or the pin or the two-factor setup changed: both are asked as usual)
      LOCAL.Device       --> device id of the client's launch notice (empty while it is not known)
    Return:
      0 --> allow (default)
      1 --> refuse: the connection is closed with a login error, no character can be selected
TR: 56TX. TX client'ı karakter listesinde raporunu gönderince çağrılır (sphere.ini'de ClientReport=1 ya da 2,
    docs/ClientApi.md Bölüm 19): yüklediği plugin'ler, anticheat'in durumu, derlemesi ve oyun dosyalarının açılışta
    sunucunun imzalı dosya listesiyle karşılaştırılması. Rapor log'a (dosyalar farklıysa ya da -noupdate'le
    denetlenmediyse uyarı) ve olay kaydına (client.report) da yazılır. Metinlerde kontrol karakteri, virgül ve tırnak
    yerine '?'. Rapor client'ın kendi beyanıdır: değiştirilmiş client yalan söyleyebilir.
    Değişkenler:
      SRC                --> client (karakter listesinde, henüz karakter yok)
      ARGS               --> client'ın derlemesi
      ARGN1              --> plugin sayısı
      ARGN2              --> anticheat'in bayrakları
      LOCAL.Account      --> hesap adı
      LOCAL.IP           --> IP adresi
      LOCAL.Plugins      --> plugin'lerin dosya adları, virgülle
      LOCAL.PluginHashes --> her plugin'in SHA-256'sı (hex), aynı sırada
      LOCAL.Files        --> oyun dosyaları: -1 bildirilmedi (eski TX client'ı), 0 denetlenmedi (liste yok), 1 sunucunun
                             listesiyle aynı, 2 farklı (listeden farklı dosyalarla devam etti), 3 denetlenmedi: oyuncu
                             denetimi kapattı (-noupdate)
      LOCAL.FilesChanged --> listeden farklı dosya sayısı (2'de)
      LOCAL.FilesNames   --> adları, virgülle (en çok 32)
      LOCAL.DeviceToken  --> cihaz jetonu (sphere.ini'de DeviceToken, Bölüm 19.9): 0 yok, 1 geçerli (bu cihazda iki
                             adımlı kod sorulmaz), 2 reddedildi (süresi dolmuş, başka anahtar, başka hesap ya da
                             cihaz, ya da iki adımlı doğrulama yeniden kurulmuş: kod sorulur)
      LOCAL.ReconnectToken --> yeniden giriş jetonu (sphere.ini'de ReconnectToken, Bölüm 43): 0 yok (olağan giriş),
                             1 geçerli (kopan oturum sürdürülüyor: pin ve iki adımlı kod sorulmaz), 2 reddedildi
                             (süresi dolmuş, ayar kapalı, başka anahtar, başka hesap ya da cihaz, ya da pin ya da iki
                             adımlı doğrulama değişmiş: ikisi de her zamanki gibi sorulur)
      LOCAL.Device       --> client'ın açılış bildirimindeki cihaz kimliği (henüz bilinmiyorsa boş)
    Dönüş:
      0 --> kabul (varsayılan)
      1 --> ret: bağlantı giriş hatasıyla kapanır, karakter seçilemez
****************************************************************************
Server / Sunucu
****************************************************************************
```

## f_onserver_start

```
EN: Called once when the server has started ("Startup complete").
TR: Sunucu açılınca ("Startup complete") bir kez çağrılır.
EN: Behind a router: write the server's public IP address here (not a domain name).
TR: Router arkasındaysa: sunucunun dış IP adresini buraya yazın (alan adı değil).
SERV.SERVIP=xxx.xxx.xxx.xxx
```

## f_onserver_exit

```
EN: Called when the server shuts down, before the world is closed.
TR: Sunucu kapanırken, dünya kapatılmadan önce çağrılır.
```

## f_onserver_exit_later

```
EN: Called at shutdown after the world was closed: no objects are left, only for logging and notices. DB.QUERY and
    DB.EXECUTE still work.
    Variables:
      LOCAL.Reason --> reason (English)
      LOCAL.Flag   --> exit code
TR: Kapanışta dünya kapatıldıktan sonra çağrılır: dünyada nesne kalmadı, sadece kayıt ve bildirim için. DB.QUERY ve
    DB.EXECUTE hâlâ çalışır.
    Değişkenler:
      LOCAL.Reason --> neden (İngilizce)
      LOCAL.Flag   --> çıkış kodu
```

## f_onserver_mode

```
EN: Called when the server mode changes (not while starting and not during resync).
    Variables:
      ARGS  --> mode name (RestockAll, GarbageCollection, Saving, Run, Exiting)
      ARGN1 --> 0.56T mode number (0 RestockAll, 1 Saving, 2 Run, 6 Exiting; -1 GarbageCollection)
      ARGN2 --> this server's mode number
TR: Sunucunun modu değişince çağrılır (açılışta ve resync'te değil).
    Değişkenler:
      ARGS  --> modun adı (RestockAll, GarbageCollection, Saving, Run, Exiting)
      ARGN1 --> 0.56T'nin mod numarası (0 RestockAll, 1 Saving, 2 Run, 6 Exiting; -1 GarbageCollection)
      ARGN2 --> bu sunucunun mod numarası
```

## f_onserver_shutdown

```
EN: 56TX. Called when a SHUTDOWN countdown starts or is cancelled.
    Variables:
      ARGN1 --> minutes (0: cancelled)
    Return:
      0 --> the server announces it to everyone (default)
      1 --> no announcement (the shutdown is still scheduled; the script announces it)
TR: 56TX. SHUTDOWN geri sayımı başlayınca ya da iptal edilince çağrılır.
    Değişkenler:
      ARGN1 --> dakika (0: iptal)
    Dönüş:
      0 --> sunucu herkese duyurur (varsayılan)
      1 --> duyurulmaz (kapanış yine zamanlanır; script kendisi duyurur)
```

## f_onserver_restart

```
EN: 56TX. Called on each announcement of a RESTART countdown: when it starts, when
    5 minutes, 1 minute, 30, 10, 5, 4, 3, 2 and 1 seconds are left, when it is
    cancelled and when the server saves the world and restarts.
    Variables:
      ARGN1 --> seconds left (0 when cancelled and when restarting now)
      ARGN2 --> 0 started, 1 reminder, 2 cancelled, 3 restarting now
    Return:
      0 --> the server announces it to everyone (default)
      1 --> no announcement (the countdown goes on; the script announces it)
TR: 56TX. RESTART geri sayımının her duyurusunda çağrılır: başlayınca, 5 dakika,
    1 dakika, 30, 10, 5, 4, 3, 2 ve 1 saniye kalınca, iptal edilince ve sunucu
    world'ü kaydedip yeniden başlarken.
    Değişkenler:
      ARGN1 --> kalan saniye (iptalde ve yeniden başlama anında 0)
      ARGN2 --> 0 başladı, 1 hatırlatma, 2 iptal, 3 şimdi yeniden başlıyor
    Dönüş:
      0 --> sunucu herkese duyurur (varsayılan)
      1 --> duyurulmaz (geri sayım sürer; script kendisi duyurur)
```

## f_onserver_timer

```
EN: Called every TimerCall (sphere.ini; minutes, or seconds with TimerCallUnit=1). TimerCall=0 turns it off.
    Variables:
      ARGN1 --> interval (in TimerCall's unit)
TR: Her TimerCall'da çağrılır (sphere.ini; dakika, TimerCallUnit=1'de saniye). TimerCall=0 kapatır.
    Değişkenler:
      ARGN1 --> aralık (TimerCall'ın biriminde)
```

## f_onserver_broadcast

```
EN: Called before a system broadcast (SERV.B, save and shutdown messages...).
    Variables:
      ARGS --> message (writable: the new text is broadcast)
    Return:
      0 --> broadcast (default)
      1 --> do not broadcast
TR: Bir sistem duyurusundan (SERV.B, save ve kapanış mesajları...) önce çağrılır.
    Değişkenler:
      ARGS --> mesaj (yazılabilir: yeni metin duyurulur)
    Dönüş:
      0 --> duyurulur (varsayılan)
      1 --> duyurulmaz
```

## f_onserver_restock

```
EN: Called when a world restock (RESTOCK) has finished.
    Variables:
      LOCAL.Sector --> 1: the sectors were restocked
      LOCAL.Item   --> 1: the item definitions were restocked
TR: Dünya restock'u (RESTOCK) bitince çağrılır.
    Değişkenler:
      LOCAL.Sector --> 1: sektörler yenilendi
      LOCAL.Item   --> 1: eşya tanımları yenilendi
```

## f_onserver_tick_slow

```
EN: 56TX. Called when a game tick took longer than SlowTickLog (ms); at most once a second, in the next tick.
    Variables:
      ARGS  --> detail of the tick (as on the "Slow tick" log line: stages, slowest timer)
      ARGN1 --> length (ms)
      ARGN2 --> SlowTickLog (ms)
      ARGN3 --> slow ticks skipped since the previous call
TR: 56TX. Bir oyun turu SlowTickLog'dan (ms) uzun sürünce çağrılır; en çok saniyede bir, sonraki turda.
    Değişkenler:
      ARGS  --> turun ayrıntısı (log'daki "Slow tick" satırınınki: aşamalar, en yavaş timer)
      ARGN1 --> süre (ms)
      ARGN2 --> SlowTickLog (ms)
      ARGN3 --> bir önceki çağrıdan beri atlanan yavaş tur
```

## f_onserver_gc

```
EN: 56TX. Called when a garbage collection finished (GARBAGE, SaveGarbageCollect; not the one at startup).
    Variables:
      ARGN1 --> objects deleted
      ARGN2 --> length (ms)
      ARGN3 --> objects left
TR: 56TX. Garbage collection bitince çağrılır (GARBAGE, SaveGarbageCollect; açılıştaki değil).
    Değişkenler:
      ARGN1 --> silinen nesne
      ARGN2 --> süre (ms)
      ARGN3 --> kalan nesne
```

## f_onserver_ldbbackup

```
EN: 56TX. Called when a backup of the SQLite files is done (LDBBackupFrequency or LDBBACKUP; not for a backup
    cancelled at shutdown).
    Variables:
      ARGS         --> folder of the backup (empty if none was written)
      ARGN1        --> 1: every file was written
      ARGN2        --> files written
      ARGN3        --> length (ms)
      LOCAL.Failed --> files with errors
      LOCAL.Size   --> bytes written to disk
      LOCAL.Manual --> 1: started by LDBBACKUP
TR: 56TX. SQLite dosyalarının yedeği bitince çağrılır (LDBBackupFrequency ya da LDBBACKUP; kapanışta bırakılan
    yedekte çağrılmaz).
    Değişkenler:
      ARGS         --> yedeğin klasörü (yazılmadıysa boş)
      ARGN1        --> 1: bütün dosyalar yazıldı
      ARGN2        --> yazılan dosya
      ARGN3        --> süre (ms)
      LOCAL.Failed --> hatalı dosya
      LOCAL.Size   --> diske yazılan byte
      LOCAL.Manual --> 1: LDBBACKUP komutuyla başladı
```

## f_onserver_gmpage

```
EN: 56TX. Called when a GM page is opened, updated or closed (GMPAGE.n.DELETE). A page deleted by the garbage
    collection is not reported.
    Variables:
      ARGS          --> reason
      ARGN1         --> 0 closed, 1 opened, 2 updated (the account's open page)
      ARGN2         --> pages waiting (when closing, without the closed one)
      ARGO          --> the page (<ARGO.REASON>, <ARGO.P>, <ARGO.TIME>, <ARGO.ACCOUNT>)
      LOCAL.Account --> account that opened the page
      LOCAL.Char    --> character that opened the page (UID)
TR: 56TX. GM page açılınca, güncellenince ya da kapanınca (GMPAGE.n.DELETE) çağrılır. GC'nin sildiği page bildirilmez.
    Değişkenler:
      ARGS          --> neden
      ARGN1         --> 0 kapandı, 1 açıldı, 2 güncellendi (hesabın açık page'i)
      ARGN2         --> bekleyen page sayısı (kapanışta kapanan hariç)
      ARGO          --> page (<ARGO.REASON>, <ARGO.P>, <ARGO.TIME>, <ARGO.ACCOUNT>)
      LOCAL.Account --> page'i açan hesap
      LOCAL.Char    --> page'i açan karakter (UID)
```

## f_onserver_ticket

```
EN: 56TX. Called when a ticket is opened, a message or a note is written to it, its status changes (closing and
    reopening included) or it is about to be deleted. Called after the action; when deleting, before the ticket
    leaves the list (its values can be read, commands are refused). Tickets: dialogs/dialogs_ticket.scp.
    Variables:
      SRC           --> who did it: a player, staff or the server
      ARGS          --> text of the message (opened, message, note)
      ARGN1         --> 0 deleting, 1 opened, 2 message, 3 note, 4 status (ticket_event_*)
      ARGN2         --> status: the old status (ticket_status_*); opened, message, note: index of the message
      ARGN3         --> 1 if staff did it
      ARGO          --> the ticket (<ARGO.ID>, <ARGO.STATUS>, <ARGO.MESSAGE.n.TEXT>, ARGO.REPLY ...)
      LOCAL.Account --> the ticket's account
      LOCAL.Char    --> character that opened the ticket (UID)
TR: 56TX. Ticket açılınca, ona mesaj ya da not yazılınca, durumu değişince (kapatma ve yeniden açma dahil) ya da
    silinecekken çağrılır. İşten sonra; silmede ticket listeden çıkmadan önce (değerleri okunur, komut verilemez).
    Ticket'lar: dialogs/dialogs_ticket.scp.
    Değişkenler:
      SRC           --> işi yapan: oyuncu, staff ya da sunucu
      ARGS          --> mesajın metni (açılış, mesaj, not)
      ARGN1         --> 0 silinecek, 1 açıldı, 2 mesaj, 3 not, 4 durum (ticket_event_*)
      ARGN2         --> durum: eski durum (ticket_status_*); açılış, mesaj, not: mesajın sırası
      ARGN3         --> işi staff yaptıysa 1
      ARGO          --> ticket (<ARGO.ID>, <ARGO.STATUS>, <ARGO.MESSAGE.n.TEXT>, ARGO.REPLY ...)
      LOCAL.Account --> ticket'ın hesabı
      LOCAL.Char    --> ticket'ı açan karakter (UID)
```

## f_onserver_report

```
EN: 56TX. Called when a report is opened (by a player or automatically by the word filter), its status changes, a
    note, an assignment or a sanction is written to it, or the target of an automatic report does it again. Called
    after the action. Reports: dialogs/dialogs_report.scp.
    Variables:
      SRC            --> who did it: a player, staff or the server (the server for an automatic report)
      ARGS           --> the text (report, note, sanction or decision; the assigned account; the new line)
      ARGN1          --> 1 opened, 2 status, 3 note, 4 assigned, 5 sanction, 6 repeated (report_event_*)
      ARGN2          --> status: the old status (report_status_*); note, assigned, sanction, repeated: ENTRY.n
      ARGN3          --> 1 if staff did it
      ARGO           --> the report (<ARGO.ID>, <ARGO.STATUS>, <ARGO.CATEGORY>, <ARGO.TARGETNAME> ...)
      LOCAL.Account  --> the reporter's account (empty for an automatic report)
      LOCAL.Target   --> UID of the target (0 for a place)
      LOCAL.Category --> the report's category
TR: 56TX. İhbar açılınca (oyuncunun ya da kelime filtresinin otomatik ihbarı), durumu değişince, not, atama ya da
    ceza yazılınca, otomatik ihbarın hedefi aynı şeyi yeniden yapınca çağrılır. İşten sonra. İhbarlar:
    dialogs/dialogs_report.scp.
    Değişkenler:
      SRC            --> işi yapan: oyuncu, staff ya da sunucu (otomatik ihbarda sunucu)
      ARGS           --> metin (açıklama, not, ceza ya da karar; atanan hesap; yeni satır)
      ARGN1          --> 1 açıldı, 2 durum, 3 not, 4 atama, 5 ceza, 6 tekrar (report_event_*)
      ARGN2          --> durum: eski durum (report_status_*); not, atama, ceza, tekrar: ENTRY.n
      ARGN3          --> işi staff yaptıysa 1
      ARGO           --> ihbar (<ARGO.ID>, <ARGO.STATUS>, <ARGO.CATEGORY>, <ARGO.TARGETNAME> ...)
      LOCAL.Account  --> ihbar edenin hesabı (otomatik ihbarda boş)
      LOCAL.Target   --> hedefin UID'si (yer ihbarında 0)
      LOCAL.Category --> ihbarın türü
```

## f_onserver_console_cmd

```
EN: 56TX. Called when a command is typed on the console (Windows window, Linux terminal, telnet); not for SERV.CONSOLE
    and not during resync pause.
    Variables:
      SRC           --> who typed it: the server or the telnet client
      ARGS          --> command (APPKEY's argument is hidden: "APPKEY ...")
      LOCAL.Source  --> window, terminal, telnet
      LOCAL.IP      --> IP address of the telnet client (empty if none)
      LOCAL.Account --> account logged in on telnet (empty if none)
    Return:
      0 --> run the command (default)
      1 --> do not run the command
TR: 56TX. Konsoldan (Windows penceresi, Linux terminali, telnet) komut girilince çağrılır; SERV.CONSOLE için ve resync
    duraklamasında çağrılmaz.
    Değişkenler:
      SRC           --> komutu giren: sunucu ya da telnet client'ı
      ARGS          --> komut (APPKEY'in argümanı gizlenir: "APPKEY ...")
      LOCAL.Source  --> window, terminal, telnet
      LOCAL.IP      --> telnet client'ının IP adresi (yoksa boş)
      LOCAL.Account --> telnet'te giriş yapan hesap (yoksa boş)
    Dönüş:
      0 --> komut çalışır (varsayılan)
      1 --> komut çalışmaz
```

## f_onserver_http_request

```
EN: 56TX. Called when a web page request arrives (UseHTTP=2).
    Variables:
      ARGS         --> path ("/status.htm")
      ARGO         --> connection
      LOCAL.Method --> GET, POST
      LOCAL.IP     --> IP address of the request
    Return:
      0 --> handle the request (default)
      1 --> send no answer and close the connection
TR: 56TX. Web sayfası isteği gelince çağrılır (UseHTTP=2).
    Değişkenler:
      ARGS         --> yol ("/status.htm")
      ARGO         --> bağlantı
      LOCAL.Method --> GET, POST
      LOCAL.IP     --> isteğin IP adresi
    Dönüş:
      0 --> istek işlenir (varsayılan)
      1 --> cevap gönderilmez, bağlantı kapanır
```

## f_onserver_script_error

```
EN: 56TX. Called when an error line is written to the log (ERROR:, CRITICAL:; script errors, engine errors, caught
    exceptions). Lines come from every thread and the function runs in the next tick of the main thread; at most 32 lines
    wait, the rest are counted. Errors of this function itself do not call it again.
    Variables:
      ARGS          --> text of the line
      ARGN1         --> level (2 critical, 3 error); LOCAL.Level too
      LOCAL.File    --> script file (if a script was running)
      LOCAL.Line    --> line
      LOCAL.Dropped --> lines that did not fit since the previous call
TR: 56TX. Log'a hata satırı yazılınca çağrılır (ERROR:, CRITICAL:; script hatası, motorun hatası, yakalanan exception).
    Satırlar her thread'den gelir, fonksiyon ana thread'in sonraki turunda çalışır; en çok 32 satır bekler, fazlası
    sayılır. Bu fonksiyonun kendi hataları onu yeniden çağırmaz.
    Değişkenler:
      ARGS          --> satırın metni
      ARGN1         --> seviye (2 kritik, 3 hata); LOCAL.Level de
      LOCAL.File    --> script dosyası (script çalışıyorduysa)
      LOCAL.Line    --> satır
      LOCAL.Dropped --> bir önceki çağrıdan beri sığmayan satır sayısı
****************************************************************************
Save
****************************************************************************
```

## f_onserver_save_before

```
EN: Called on every save request, before f_onserver_save and before the disk space check.
TR: Her save isteğinde, f_onserver_save'den ve disk alanı denetiminden önce çağrılır.
```

## f_onserver_save

```
EN: Called before a world save starts.
    Variables:
      ARGN1 --> 1: save at once, not in the background (writable)
      ARGN2 --> save stage
    Return:
      0 --> save (default)
      1 --> do not save
TR: Dünya save'i başlamadan önce çağrılır.
    Değişkenler:
      ARGN1 --> 1: arka planda değil, hemen kaydedilir (yazılabilir)
      ARGN2 --> save aşaması
    Dönüş:
      0 --> kaydedilir (varsayılan)
      1 --> kaydedilmez
EN: Uncomment while building the world, so static items are saved with every save too; comment it again on a live
    server to keep saves fast (then save static items with .SERV.SAVESTATICS).
TR: Dünyayı kurarken açın, statik eşyalar da her save'de kaydedilsin; canlı sunucuda save'ler hızlı kalsın diye yeniden
    kapatın (o zaman statik eşyaları .SERV.SAVESTATICS ile kaydedin).
SERV.SAVESTATICS
```

## f_onserver_save_try

```
EN: Called when a new save begins writing its files.
    Variables:
      ARGN1 --> 1: save at once
      ARGN2 --> save stage
TR: Yeni bir save dosyalarını yazmaya başlarken çağrılır.
    Değişkenler:
      ARGN1 --> 1: hemen kaydediliyor
      ARGN2 --> save aşaması
```

## f_onserver_save_stage

```
EN: Called when a save stage failed; the save is then cancelled and the previous save stays.
    Variables:
      ARGN1 --> next stage
TR: Bir save aşaması hata verince çağrılır; ardından save iptal edilir, önceki save kalır.
    Değişkenler:
      ARGN1 --> sıradaki aşama
```

## f_onserver_save_force

```
EN: Called when a save was done in one go (not in the background).
    Variables:
      ARGN1 --> 1: succeeded, 0: failed or cancelled
      ARGN2 --> last stage
TR: Save bir seferde (arka planda değil) bitirilince çağrılır.
    Değişkenler:
      ARGN1 --> 1: başarılı, 0: başarısız ya da iptal
      ARGN2 --> son aşama
```

## f_onserver_save_ok

```
EN: Called after a save request succeeded.
    Variables:
      ARGN1 --> 1: saved at once
      ARGN2 --> save stage
TR: Bir save isteği başarılı olunca çağrılır.
    Değişkenler:
      ARGN1 --> 1: hemen kaydedildi
      ARGN2 --> save aşaması
```

## f_onserver_save_fail

```
EN: Called after a save request failed; the previous save stays.
    Variables:
      ARGN1 --> 1: it was a save at once
      ARGN2 --> save stage
TR: Bir save isteği başarısız olunca çağrılır; önceki save kalır.
    Değişkenler:
      ARGN1 --> 1: hemen kaydetmeydi
      ARGN2 --> save aşaması
```

## f_onserver_save_finished

```
EN: Called when the world save has completely finished (also at the end of a background save).
    Variables:
      ARGS --> time it took (seconds, 4 decimals)
TR: Dünya save'i tamamen bitince çağrılır (arka plan save'inin sonunda da).
    Değişkenler:
      ARGS --> sürdüğü zaman (saniye, 4 ondalık)
EN: Time of the last save and how long it took, for dialogs and the staff.
TR: Son save'in saati ve ne kadar sürdüğü, dialog'lar ve staff için.
```

## f_onserver_lowdisk

```
EN: 56TX. Called when a save was cancelled because the disk has not enough free space.
    Variables:
      ARGN1 --> free space (KB)
      ARGN2 --> space needed (KB)
      ARGN3 --> 1: statics save
    Return:
      0 --> the server announces it to everyone (default)
      1 --> no announcement
TR: 56TX. Diskte yer yetmediği için save iptal edilince çağrılır.
    Değişkenler:
      ARGN1 --> boş alan (KB)
      ARGN2 --> gereken (KB)
      ARGN3 --> 1: statics save'i
    Dönüş:
      0 --> sunucu herkese duyurur (varsayılan)
      1 --> duyurulmaz
****************************************************************************
Resync
****************************************************************************
```

## f_onserver_resync_start

```
EN: Called when a resync starts, before the scripts are released.
    Variables:
      ARGN1 --> 1
TR: Resync başlarken, script'ler bırakılmadan önce çağrılır.
    Değişkenler:
      ARGN1 --> 1
```

## f_onserver_resync_restart

```
EN: Called after the scripts were loaded again; then f_onserver_resync_success or f_onserver_resync_failed.
TR: Script'ler yeniden yüklendikten sonra çağrılır; ardından f_onserver_resync_success ya da f_onserver_resync_failed.
```

## f_onserver_resync_success

```
EN: Called when the resync succeeded.
    Variables:
      ARGN1 --> 1: the result is broadcast to everyone
TR: Resync başarılı olunca çağrılır.
    Değişkenler:
      ARGN1 --> 1: sonuç herkese duyurulur
```

## f_onserver_resync_failed

```
EN: Called when the resync failed.
TR: Resync başarısız olunca çağrılır.
****************************************************************************
IP and connections / IP ve bağlantılar
****************************************************************************
```

## f_onserver_blockip

```
EN: Called when an IP address is blocked.
    Variables:
      ARGS  --> IP address
      ARGN1 --> block time in seconds (writable; negative: permanent)
TR: Bir IP adresi engellenince çağrılır.
    Değişkenler:
      ARGS  --> IP adresi
      ARGN1 --> engel süresi, saniye (yazılabilir; eksi: kalıcı)
```

## f_onserver_unblockip

```
EN: Called when the block of an IP address is lifted (only for a blocked IP).
    Variables:
      ARGS --> IP address
TR: Bir IP adresinin engeli kalkınca çağrılır (sadece engelli IP için).
    Değişkenler:
      ARGS --> IP adresi
```

## f_onserver_connectreq_ex

```
EN: Called when a new connection is rejected: blocked IP, ConnectingMaxIP, ClientMaxIP, MaxPings or
    MaxConnectRequestsPerIP reached.
    Variables:
      ARGS                         --> IP address
      LOCAL.TIME_CUR_CONNECTED_MS  --> time of this connection attempt (ms)
      LOCAL.TIME_LAST_CONNECTED_MS --> time of the previous connection (ms)
      LOCAL.PINGS                  --> pings of this IP
      LOCAL.CONNECTION_REQUESTS    --> connection attempts of this IP
      LOCAL.ALIVE_CONNECTIONS      --> open connections of this IP
      LOCAL.PENDING_CONNECTING     --> connections of this IP still connecting
      LOCAL.BAN_TIMEOUT            --> block time in seconds (writable; default 5 minutes, negative: permanent)
    Return:
     -1 --> only reject the connection, write that the warnings are ignored
      1 --> only reject the connection
      2 --> reject and block the IP for LOCAL.BAN_TIMEOUT seconds (default)
TR: Yeni bir bağlantı reddedilince çağrılır: engelli IP, ConnectingMaxIP, ClientMaxIP, MaxPings ya da
    MaxConnectRequestsPerIP doldu.
    Değişkenler:
      ARGS                         --> IP adresi
      LOCAL.TIME_CUR_CONNECTED_MS  --> bu bağlantı denemesinin zamanı (ms)
      LOCAL.TIME_LAST_CONNECTED_MS --> bir önceki bağlantının zamanı (ms)
      LOCAL.PINGS                  --> bu IP'nin ping'leri
      LOCAL.CONNECTION_REQUESTS    --> bu IP'nin bağlantı denemeleri
      LOCAL.ALIVE_CONNECTIONS      --> bu IP'nin açık bağlantıları
      LOCAL.PENDING_CONNECTING     --> bu IP'nin hâlâ bağlanmakta olan bağlantıları
      LOCAL.BAN_TIMEOUT            --> engel süresi, saniye (yazılabilir; varsayılan 5 dakika, eksi: kalıcı)
    Dönüş:
     -1 --> sadece bağlantı reddedilir, uyarıların yok sayıldığı yazılır
      1 --> sadece bağlantı reddedilir
      2 --> bağlantı reddedilir ve IP LOCAL.BAN_TIMEOUT saniye engellenir (varsayılan)
```

## f_onserver_connection_acquired

```
EN: Called when a new connection passed the security checks and is accepted.
    Variables:
      ARGS  --> IP address
      ARGN1 --> time of the previous connection of this IP (ms)
      ARGN2 --> time of this connection (ms)
    The return value is not used.
TR: Yeni bir bağlantı güvenlik denetimlerini geçip kabul edilince çağrılır.
    Değişkenler:
      ARGS  --> IP adresi
      ARGN1 --> bu IP'nin bir önceki bağlantısının zamanı (ms)
      ARGN2 --> bu bağlantının zamanı (ms)
    Dönüş değeri kullanılmaz.
****************************************************************************
Console window (Windows) / Konsol penceresi (Windows)
****************************************************************************
```

## f_onserver_window_minimize

```
EN: Called when the console window is minimized (to the taskbar or hidden to the tray, sphere.ini WindowMinimize). It runs in the next tick of the main thread.
TR: Konsol penceresi küçültülünce (sphere.ini'nin WindowMinimize'ına göre görev çubuğuna ya da bildirim alanına) çağrılır. Ana thread'in sonraki turunda çalışır.
```

## f_onserver_window_restore

```
EN: Called when the minimized console window is restored (not when a maximized window returns to its size). It runs in the next tick of the main thread.
TR: Küçültülmüş konsol penceresi geri açılınca çağrılır (büyütülmüş pencerenin eski boyutuna dönmesi değil). Ana thread'in sonraki turunda çalışır.
```

## f_onserver_onclose_query

```
EN: Called when the console window is closed and the "Are you sure?" question is asked. It runs in the next tick of the
    main thread and cannot stop the shutdown.
TR: Konsol penceresi kapatılırken "Emin misiniz?" sorusu açılınca çağrılır. Ana thread'in sonraki turunda çalışır,
    kapanışı durduramaz.
****************************************************************************
Database / Veritabanı
****************************************************************************
```

## f_onserver_db_connect

```
EN: Called when a database connection is opened (every named connection).
    Variables:
      LOCAL.Connection --> name of the connection ("default" for the one in [SPHERE])
TR: Bir veritabanı bağlantısı açılınca çağrılır (her isimli bağlantı).
    Değişkenler:
      LOCAL.Connection --> bağlantının adı ([SPHERE]'dekininki "default")
```

## f_onserver_db_close

```
EN: Called before an open database connection is closed (not at shutdown).
    Variables:
      LOCAL.Connection --> name of the connection
TR: Açık bir veritabanı bağlantısı kapanmadan önce çağrılır (kapanışta değil).
    Değişkenler:
      LOCAL.Connection --> bağlantının adı
```

## f_onserver_db_query

```
EN: Called for every DB.QUERY before it runs (for an asynchronous query later, in the main thread). Called often.
    Variables:
      ARGS             --> the query
      LOCAL.Connection --> name of the connection
TR: Her DB.QUERY için, sorgu çalışmadan önce çağrılır (asenkron sorguda sonradan, ana thread'de). Sık çağrılır.
    Değişkenler:
      ARGS             --> sorgu
      LOCAL.Connection --> bağlantının adı
```

## f_onserver_db_execute

```
EN: Called for every DB.EXECUTE before it runs (for an asynchronous one later, in the main thread). Called often.
    Variables:
      ARGS             --> the query
      LOCAL.Connection --> name of the connection
TR: Her DB.EXECUTE için, sorgu çalışmadan önce çağrılır (asenkronda sonradan, ana thread'de). Sık çağrılır.
    Değişkenler:
      ARGS             --> sorgu
      LOCAL.Connection --> bağlantının adı
```

## f_onserver_db_tick

```
EN: Called before the default database connection is checked, every KeepAlive seconds.
    Variables:
      ARGN1 --> 0
      ARGN2 --> KeepAlive in seconds (writable: the new interval)
TR: Default veritabanı bağlantısı yoklanmadan önce, KeepAlive saniyede bir çağrılır.
    Değişkenler:
      ARGN1 --> 0
      ARGN2 --> KeepAlive, saniye (yazılabilir: yeni aralık)
****************************************************************************
WorldMap service / WorldMap servisi (UOSoft ClassicUO)
****************************************************************************
```

## f_onworldmap_room

```
EN: 56TX. WorldMap room (WorldMap=1): a room is about to be created or joined (request: the service's own checks
    passed; RETURN 1 refuses, the client gets NotAllowed), was created, joined, left, removed. The service runs in its
    own thread: it waits for a request's answer at most 2 seconds (then allows it, e.g. during a save); the other
    events come after the fact, in order. <SERV.WORLDMAP.ROOM.n.x> and <SRC.WORLDMAPROOM> already show the change.
    Variables:
      SRC            --> the player (the server when a room is removed)
      ARGS           --> name of the room
      ARGN1          --> 0 create, 1 join (requests), 2 created, 3 joined, 4 left, 5 removed (worldmap_event_*)
      ARGN2          --> left: 0 self, 1 disconnected, 2 room closed, 3 kicked (worldmap_left_*);
                         removed: 0 empty, 1 closed (worldmap_closed_*)
      ARGN3          --> members (join request: now, other events: after)
      LOCAL.Room     --> id of the room (empty in the create request)
      LOCAL.Owner    --> owner of the room (UID; the new owner when the owner left)
      LOCAL.Password --> 1 if the room has a password
      LOCAL.Account  --> the player's account
TR: 56TX. WorldMap odası (WorldMap=1): oda açılacak ya da odaya girilecek (istek: servisin kendi denetimleri geçti;
    RETURN 1 reddeder, client NotAllowed alır), açıldı, girildi, çıkıldı, silindi. Servis kendi thread'inde çalışır:
    isteğin cevabını en çok 2 saniye bekler (sonra izin verir, ör. save sırasında); öteki olaylar olduktan sonra,
    sırasıyla gelir. <SERV.WORLDMAP.ROOM.n.x> ve <SRC.WORLDMAPROOM> değişikliği zaten gösterir.
    Değişkenler:
      SRC            --> oyuncu (oda silinince sunucu)
      ARGS           --> odanın adı
      ARGN1          --> 0 açılacak, 1 girilecek (istekler), 2 açıldı, 3 girildi, 4 çıkıldı, 5 silindi (worldmap_event_*)
      ARGN2          --> çıkış: 0 kendisi, 1 bağlantı kapandı, 2 oda kapatıldı, 3 çıkarıldı (worldmap_left_*);
                         silinme: 0 boşaldı, 1 kapatıldı (worldmap_closed_*)
      ARGN3          --> üye sayısı (girme isteğinde şimdiki, öteki olaylarda sonraki)
      LOCAL.Room     --> odanın kimliği (açma isteğinde boş)
      LOCAL.Owner    --> odanın sahibi (UID; sahip çıkınca yeni sahip)
      LOCAL.Password --> şifreli oda 1
      LOCAL.Account  --> oyuncunun hesabı
```

## f_onvoice

```
EN: 56TX. Voice chat (Voice=1): voice is about to be turned on (request; RETURN 1 refuses, the client gets
    VoiceDisabled), was turned on, off, or penalised for sustained violations. <SRC.VOICECHAT> shows the change.
    Variables:
      SRC           --> the player
      ARGN1         --> 0 enable (request), 1 enabled, 2 disabled, 3 penalty (voice_event_*)
      ARGN2         --> disabled: 0 self, 1 disconnected, 2 server (Voice=0, SERV.VOICE.DISABLE), 3 penalty
                        (voice_off_*); penalty: seconds
      LOCAL.Account --> the player's account
TR: 56TX. Sesli sohbet (Voice=1): ses açılacak (istek; RETURN 1 reddeder, client VoiceDisabled alır), açıldı,
    kapandı ya da sürekli ihlal yüzünden ceza aldı. <SRC.VOICECHAT> değişikliği gösterir.
    Değişkenler:
      SRC           --> oyuncu
      ARGN1         --> 0 açılacak (istek), 1 açıldı, 2 kapandı, 3 ceza (voice_event_*)
      ARGN2         --> kapanış: 0 kendisi, 1 bağlantı kapandı, 2 sunucu (Voice=0, SERV.VOICE.DISABLE), 3 ceza
                        (voice_off_*); ceza: saniye
      LOCAL.Account --> oyuncunun hesabı
```

## f_onprofileshare

```
EN: 56TX. Profile share (ProfileShare=1): a profile is about to be offered (request: the face to face rule passed;
    RETURN 1 refuses, the sender gets ShareDisabled), was offered, the transfer ended.
    Variables:
      SRC           --> the sender
      ARGO          --> the recipient
      ARGN1         --> 0 offer (request), 1 offered, 2 finished (profileshare_event_*)
      ARGN2         --> size of the package in bytes; finished: bytes transferred
      ARGN3         --> finished: 0 delivered, 1 declined, 2 cancelled, 3 timed out, 4 a side left, 5 the
                        recipient's client could not take it, 6 bad chunk (profileshare_*)
      LOCAL.Target  --> UID of the recipient
      LOCAL.Share   --> number of the transfer (0 in the request)
      LOCAL.Account --> the sender's account
TR: 56TX. Profil paylaşımı (ProfileShare=1): profil teklif edilecek (istek: yüz yüze şartı geçti; RETURN 1 reddeder,
    gönderen ShareDisabled alır), teklif edildi, aktarım bitti.
    Değişkenler:
      SRC           --> gönderen
      ARGO          --> alıcı
      ARGN1         --> 0 teklif edilecek (istek), 1 teklif edildi, 2 bitti (profileshare_event_*)
      ARGN2         --> paketin boyu (byte); bitişte aktarılan
      ARGN3         --> bitiş: 0 teslim edildi, 1 reddedildi, 2 iptal, 3 süre doldu, 4 taraflardan biri ayrıldı,
                        5 alıcının client'ı kabul edemedi, 6 bozuk parça (profileshare_*)
      LOCAL.Target  --> alıcının UID'si
      LOCAL.Share   --> aktarımın numarası (istekte 0)
      LOCAL.Account --> gönderenin hesabı
```

