# ZabolotnaMytoslava_pr1
# Практична робота № 1
 
**Дисципліна:** Основи побудови інформаційних систем та мереж
 
**Тема:** Спостереження за процесом звернення до вебресурсу. Побудова власної моделі рівнів взаємодії
 
| | |
|---|---|
| **Прізвище, ім'я** | **Заболотна Мирослава** |
| **Група** | **ЗКН-21** |
| **Номер варіанта** | **20** |
| **Список (Додаток А)** | **Група 1** |
| **Домен варіанта** | **archlinux.org** |
| **Середовище виконання** | **Killercoda, Ubuntu 24.04 (у браузері)** |
| **Версія curl** | **curl 8.5.0** |
| **Дата виконання** | **30.11.2026** |
 
---
 
## Частина A. Збір експериментальних даних
 
> Усі `curl` виконано з ключами `-s` (прибрати індикатор прогресу) та `-m 20` (ліміт часу 20 с), вивід збережено у файл через `> файл 2>&1` і показано командою `cat`. Діагностичні рядки `*`, `>`, `<` збережено повністю.
 
### A.1. Запит із діагностичним виводом
 
**Команда:**
 
```
curl -sv -m 20 https://archlinux.org > raw/a1-curl-https.txt 2>&1
cat raw/a1-curl-https.txt
```
 
**Вивід:**
 
```
* Host archlinux.org:443 was resolved.
* IPv6: 2604:cac0:a104:d::3
* IPv4: 209.126.35.79
*   Trying 209.126.35.79:443...
* Connected to archlinux.org (209.126.35.79) port 443
* ALPN: curl offers h2,http/1.1
} [5 bytes data]
* TLSv1.3 (OUT), TLS handshake, Client hello (1):
} [512 bytes data]
*  CAfile: /etc/ssl/certs/ca-certificates.crt
*  CApath: /etc/ssl/certs
{ [5 bytes data]
* TLSv1.3 (IN), TLS handshake, Server hello (2):
{ [122 bytes data]
* TLSv1.3 (IN), TLS handshake, Encrypted Extensions (8):
{ [19 bytes data]
* TLSv1.3 (IN), TLS handshake, Certificate (11):
{ [3414 bytes data]
* TLSv1.3 (IN), TLS handshake, CERT verify (15):
{ [78 bytes data]
* TLSv1.3 (IN), TLS handshake, Finished (20):
{ [52 bytes data]
* TLSv1.3 (OUT), TLS change cipher, Change cipher spec (1):
} [1 bytes data]
* TLSv1.3 (OUT), TLS handshake, Finished (20):
} [52 bytes data]
* SSL connection using TLSv1.3 / TLS_AES_256_GCM_SHA384 / X25519 / id-ecPublicKey
* ALPN: server accepted h2
* Server certificate:
*  subject: CN=archlinux.org
*  start date: Oct 10 14:31:58 2026 GMT
*  expire date: Jan  8 14:31:57 2027 GMT
*  subjectAltName: host "archlinux.org" matched cert's "archlinux.org"
*  issuer: C=US; O=Let's Encrypt; CN=YE1
*  SSL certificate verify ok.
*   Certificate level 0: Public key type EC/prime256v1 (256/128 Bits/secBits), signed using ecdsa-with-SHA384
*   Certificate level 1: Public key type EC/secp384r1 (384/192 Bits/secBits), signed using ecdsa-with-SHA384
*   Certificate level 2: Public key type EC/secp384r1 (384/192 Bits/secBits), signed using ecdsa-with-SHA384
*   Certificate level 3: Public key type EC/secp384r1 (384/192 Bits/secBits), signed using ecdsa-with-SHA384
} [5 bytes data]
* using HTTP/2
* [HTTP/2] [1] OPENED stream for https://archlinux.org/
* [HTTP/2] [1] [:method: GET]
* [HTTP/2] [1] [:scheme: https]
* [HTTP/2] [1] [:authority: archlinux.org]
* [HTTP/2] [1] [:path: /]
* [HTTP/2] [1] [user-agent: curl/8.5.0]
* [HTTP/2] [1] [accept: */*]
} [5 bytes data]
> GET / HTTP/2
> Host: archlinux.org
> User-Agent: curl/8.5.0
> Accept: */*
> 
{ [5 bytes data]
* TLSv1.3 (IN), TLS handshake, Newsession Ticket (4):
{ [265 bytes data]
* TLSv1.3 (IN), TLS handshake, Newsession Ticket (4):
{ [265 bytes data]
* old SSL session ID is stale, removing
{ [5 bytes data]
< HTTP/2 200 
< server: nginx
< date: Wed, 02 Dec 2026 06:48:26 GMT
< content-type: text/html; charset=utf-8
< content-length: 24672
< cache-control: max-age=307
< content-security-policy: form-action 'self'; default-src 'self'; base-uri 'none'; frame-ancestors 'none'; img-src 'self' data:; script-src 'self'
< etag: "9e01592603837aaaaf43435251f6635a"
< x-content-type-options: nosniff
< referrer-policy: strict-origin
< cross-origin-opener-policy: same-origin
< x-frame-options: DENY
< vary: Cookie
< strict-transport-security: max-age=31536000; includeSubdomains; preload
< x-cache-status: HIT
< 
{ [15962 bytes data]
<!DOCTYPE html>
 
<html lang="en">
<head>
    <meta charset="utf-8" />
    <meta name="theme-color" content="#08C" />
    <title>Arch Linux</title>
    <link rel="stylesheet" type="text/css" href="/static/archlinux_common_style/navbar.css">
    <link rel="stylesheet" type="text/css" href="/static/archweb.css" media="screen" />
    <link rel="icon" type="image/png" href="/static/archlinux_common_style/favicon.png" />
    <link rel="shortcut icon" type="image/png" href="/static/archlinux_common_style/favicon.png" />
    <link rel="apple-touch-icon" href="/static/archlinux_common_style/apple-touch-icon-57x57.png" />
    <link rel="apple-touch-icon" sizes="72x72" href="/static/archlinux_common_style/apple-touch-icon-72x72.png" />
    <link rel="apple-touch-icon" sizes="114x114" href="/static/archlinux_common_style/apple-touch-icon-114x114.png" />
    <link rel="apple-touch-icon" sizes="144x144" href="/static/archlinux_common_style/apple-touch-icon-144x144.png" />
    <link rel="search" type="application/opensearchdescription+xml" href="/opensearch/packages/" title="Arch Linux Packages" />
    
<link rel="alternate" type="application/rss+xml" title="Arch Linux News Updates" href="/feeds/news/" />
<link rel="alternate" type="application/rss+xml" title="Arch Linux Package Updates" href="/feeds/packages/" />
<script type="text/javascript" src="/static/homepage.js" defer></script>
<link rel="me" href="https://fosstodon.org/@archlinux" title="Arch Linux Mastodon" />
 
</head>
<body class="">
    <header class="anb-home">
        <div id="archnavbar">
        <div id="logo"><a href="/" title="Return to the main page">Arch Linux</a></div>
        <div id="archnavbarmenu">
                <ul id="archnavbarlist">
                        <li id="anb-home"><a href="/" title="Arch news, packages, projects and more">Home</a></li>
                        <li id="anb-packages"><a href="/packages/" title="Arch Package Database">Packages</a></li>
                        <li id="anb-forums"><a href="https://bbs.archlinux.org/" title="Community forums">Forums</a></li>
                        <li id="anb-wiki"><a href="https://wiki.archlinux.org/" title="Community documentation">Wiki</a></li>
                        <li id="anb-gitlab"><a href="https://gitlab.archlinux.org/archlinux" title="GitLab">GitLab</a></li>
                        <li id="anb-security"><a href="https://security.archlinux.org/" title="Arch Linux Security Tracker">Security</a></li>
                        <li id="anb-aur"><a href="https://aur.archlinux.org/" title="Arch Linux User Repository">AUR</a></li>
                        <li id="anb-download"><a href="/download/" title="Get Arch Linux">Download</a></li>
                </ul>
        </div>
</div>
 
    </header>
    <div id="content">
        <div id="archdev-navbar">
            
        </div>
        
        
            <div id="content-left-wrapper">
                <div id="content-left">
                    
 
<div id="intro" class="box">
    <h2>A simple, lightweight distribution</h2>
 
    <p>You've reached the website for <strong>Arch Linux</strong>, a
    lightweight and flexible Linux® distribution that tries to Keep It
    Simple.</p>
 
    <p>Currently we have official packages optimized for the x86-64
    architecture. We complement our official package sets with a
    <a href="https://aur.archlinux.org/" title="Arch User Repository (AUR)">
        community-operated package repository</a> that grows in size and
    quality each and every day.</p>
 
    <p>Our strong community is diverse and helpful, and we pride ourselves
    on the range of skillsets and uses for Arch that stem from it. Please
    check out our <a href="https://bbs.archlinux.org/" title="Arch Forums">forums</a>
    and <a href="https://lists.archlinux.org/" title="Arch Mailing Lists">mailing lists</a>
    to get your feet wet. Also glance through our <a href="https://wiki.archlinux.org/"
        title="Arch Wiki">wiki</a>
    if you want to learn more about Arch.</p>
 
    <p class="readmore"><a href="/about/"
        title="Learn more about Arch Linux">Learn more...</a></p>
</div>
 
<div id="news">
    <h3>
        <a href="/news/" title="Browse the news archives">Latest News</a>
        <span class="arrow"></span>
    </h3>
 
    <a href="/feeds/news/" title="Arch News RSS Feed"
        class="rss-icon"><img src="/static/rss.svg" alt="RSS Feed" /></a>
 
    
    <h4>
        <a href="/news/update-to-php-8512-andor-php-legacy-8336-to-prevent-remote-code-execution/"
            title="View full article: Update to php ≥ 8.5.12 and/or php-legacy ≥ 8.3.36 to prevent remote code execution">Update to php ≥ 8.5.12 and/or php-legacy ≥ 8.3.36 to prevent remote code execution</a>
    </h4>
    <p class="timestamp">2026-10-21</p>
    <div class="article-content">
        <p>PHP versions prior to 8.5.12 and 8.3.36 are affected by <a href="https://www.cve.org/CVERecord?id=CVE-2026-109618">CVE-2026-109618</a> and <a href="https://www.cve.org/CVERecord?id=CVE-2026-109619">CVE-2026-109619</a>, which allow for remote code execution.</p>
<p>For any system publicly exposing a PHP application with the help of a prior version of PHP, we urge users to upgrade those systems to the latest available version of PHP (php ≥ 8.5.12 and php-legacy ≥ 8.3.36) immediately.</p>
<p>Edit: For further details and instructions, please refer to the Arch Linux Security Advisories <a href="https://security.archlinux.org/ASA-202610-1">ASA-202610-1</a> and <a href="https://security.archlinux.org/ASA-202610-2">ASA-202610-2</a>.</p>
        
    </div>
    
    <h4>
        <a href="/news/update-to-ca-certificates-mozilla-31311-1-to-prevent-man-in-the-middle-attacks/"
            title="View full article: Update to ca-certificates-mozilla ≥ 3.131.1-1 to prevent man-in-the-middle attacks">Update to ca-certificates-mozilla ≥ 3.131.1-1 to prevent man-in-the-middle attacks</a>
    </h4>
    <p class="timestamp">2026-10-21</p>
    <div class="article-content">
        <p>On 2026-10-20 it was revealed, that <a href="https://emudhra.we-have-a-problem.com/">several certificates of the eMudhra intermediate Certificate Authority have been compromised</a>.</p>
<p>The compromised certificates have been removed/invalidated with ca-certificates-mozilla ≥ 3.131.1-1.</p>
<p>Without an update to this central certificate bundle, systems are susceptible to man-in-the-middle attacks. As such, we urge everyone to upgrade their systems immediately.</p>
    </div>
    
    <h4>
        <a href="/news/mkinitcpio-42-requires-manual-intervention-for-tpm2-based-unlocking-of-luks-devices/"
            title="View full article: Mkinitcpio &gt;=42 requires manual intervention for TPM2-based unlocking of LUKS devices">Mkinitcpio &gt;=42 requires manual intervention for TPM2-based unlocking of LUKS devices</a>
    </h4>
    <p class="timestamp">2026-09-22</p>
    <div class="article-content">
        <p>Starting with package version <code>42-1</code>, the mkinitcpio systemd hook now includes <code>systemd-pcrosseparator.service</code> (as <a href="https://github.com/systemd/systemd/blob/1f9d56a7ab1d814044ac02939b42fd0efb99a8ab/NEWS#L69">intended by systemd v261</a>).</p>
<p>This affects the measurements of PCR values <code>0-7</code>, <code>9</code> and <code>12-14</code>. If you configured the systemd hook and unlock LUKS partitions, that depend on these values, you need to re-enroll the <a href="https://wiki.archlinux.org/title/Trusted_Platform_Module">TPM2</a> in use.</p>
<p>For guidance, please refer to <a href="https://man.archlinux.org/man/systemd-cryptenroll.1">systemd-cryptenroll(1)</a>, or the <a href="https://wiki.archlinux.org/title/Systemd-cryptenroll">ArchWiki article on systemd-cryptenroll</a>, when using pinned values. Refer to <a href="https://man.archlinux.org/man/core/systemd/systemd-pcrlock.8">systemd-pcrlock(8)</a>, when relying on custom policies and a disabled <code>systemd-pcrlock-make-policy.service</code>.</p>
    </div>
    
    <h4>
        <a href="/news/virtualbox-ext-vnc-7212-2-requires-manual-intervention/"
            title="View full article: virtualbox-ext-vnc &gt;= 7.2.12-2 requires manual intervention">virtualbox-ext-vnc &gt;= 7.2.12-2 requires manual intervention</a>
    </h4>
    <p class="timestamp">2026-07-21</p>
    <div class="article-content">
        <p>Previously, we installed its contents in a way that made <code>pacman</code> not aware of the files (using <code>VBoxManage extpack install ...</code> from an install script). To mitigate issues during upgrade, you can use one of the following methods:</p>
<ul>
<li>Uninstall <code>virtualbox-ext-vnc</code> before upgrading the system, then installing it again.</li>
<li>Run <code>VBoxManage extpack uninstall &#x27;VNC&#x27;</code> as root before upgrading the system.</li>
<li>Instruct <code>pacman</code> once to overwrite the existing files:</li>
</ul>
<p><code>pacman -Syu --overwrite &#x27;/usr/lib/virtualbox/ExtensionPacks/VNC/*&#x27;</code></p>
    </div>
    
    <h4>
        <a href="/news/active-aur-malicious-packages-incident/"
            title="View full article: Active AUR malicious packages incident">Active AUR malicious packages incident</a>
    </h4>
    <p class="timestamp">2026-06-12</p>
    <div class="article-content">
        <p>We are currently experiencing a high volume of malicious package adoptions and updates in the Arch User Repository.</p>
<p>We are actively working to track down existing malicious commits and attempting to prevent additional malicious commits from being pushed. While this is happening, and while we work to create a more permanent solution, users may see issues with the following:</p>
<ul>
<li>Creating new accounts on the AUR</li>
<li>Pushing package updates</li>
<li>Adopting or creating new packages</li>
</ul>
<p>We continue to encourage all users of AUR packages to review <em>all</em> PKGBUILD and install script changes when updating, especially …</p>
    </div>
    
    <h3>
        <a href="/news/"
            title="Browse the news archives">Older News</a>
        <span class="arrow"></span>
    </h3>
    <dl class="newslist">
    
        <dt>2026-06-04</dt>
        <dd>
            <a href="/news/arch-linux-2026-leader-election-results/"
                title="View full article: Arch Linux 2026 Leader Election Results">Arch Linux 2026 Leader Election Results</a>
        </dd>
    
    
        <dt>2026-05-25</dt>
        <dd>
            <a href="/news/breaking-changes-for-all-users-of-varnish-which-is-renamed-to-vinyl-cache/"
                title="View full article: Breaking changes for all users of `varnish`, which is renamed to `vinyl-cache`">Breaking changes for all users of `varnish`, which is renamed to `vinyl-cache`</a>
        </dd>
    
    
        <dt>2026-04-07</dt>
        <dd>
            <a href="/news/kea-1303-6-update-requires-manual-intervention/"
                title="View full article: kea &gt;= 1:3.0.3-6 update requires manual intervention">kea &gt;= 1:3.0.3-6 update requires manual intervention</a>
        </dd>
    
    
        <dt>2026-04-05</dt>
        <dd>
            <a href="/news/iptables-now-defaults-to-the-nft-backend/"
                title="View full article: iptables now defaults to the nft backend">iptables now defaults to the nft backend</a>
        </dd>
    
    
        <dt>2025-12-20</dt>
        <dd>
            <a href="/news/nvidia-590-driver-drops-pascal-support-main-packages-switch-to-open-kernel-modules/"
                title="View full article: NVIDIA 590 driver drops Pascal and lower support; main packages switch to Open Kernel Modules">NVIDIA 590 driver drops Pascal and lower support; main packages switch to Open Kernel Modules</a>
        </dd>
    
    
        <dt>2025-12-11</dt>
        <dd>
            <a href="/news/net-packages-may-require-manual-intervention/"
                title="View full article: .NET packages may require manual intervention">.NET packages may require manual intervention</a>
        </dd>
    
    
        <dt>2025-11-06</dt>
        <dd>
            <a href="/news/waydroid-154-3-update-may-require-manual-intervention/"
                title="View full article: waydroid &gt;= 1.5.4-3 update may require manual intervention">waydroid &gt;= 1.5.4-3 update may require manual intervention</a>
        </dd>
    
    
        <dt>2025-10-31</dt>
        <dd>
            <a href="/news/dovecot-24-requires-manual-intervention/"
                title="View full article: dovecot &gt;= 2.4 requires manual intervention">dovecot &gt;= 2.4 requires manual intervention</a>
        </dd>
    
    
        <dt>2025-08-21</dt>
        <dd>
            <a href="/news/recent-services-outages/"
                title="View full article: Recent service outages">Recent service outages</a>
        </dd>
    
    
        <dt>2025-08-04</dt>
        <dd>
            <a href="/news/zabbix-741-2-may-requires-manual-intervention/"
                title="View full article: zabbix &gt;= 7.4.1-2 may require manual intervention">zabbix &gt;= 7.4.1-2 may require manual intervention</a>
        </dd>
    </dl>
    
</div>
 
 
                </div>
            </div>
            <div id="content-right">
                
 
<div id="pkgsearch" class="widget">
    <form id="pkgsearch-form" method="get" action="/packages/">
        <fieldset>
            <label for="pkgsearch-field">Package Search:</label>
            <input id="pkgsearch-field" type="text" name="q" size="18" maxlength="200" autocomplete="off" />
        </fieldset>
    </form>
</div>
 
<div id="pkg-updates" class="widget box">
    <h3>Recent Updates <span class="more">(<a href="/packages/?sort=-last_update"
            title="Browse all of the latest packages">more</a>)</span></h3>
 
    <a href="/feeds/packages/" title="Arch Package Updates RSS Feed"
        class="rss-icon"><img src="/static/rss.svg" alt="RSS Feed" /></a>
 
    <table>
        
        <tr>
            <td class="pkg-name"><span class="extra">zigbee2mqtt 2.14.4-1</span></td>
            <td class="pkg-arch">
                <a href="/packages/extra/x86_64/zigbee2mqtt/"
                    title="Details for zigbee2mqtt [extra]">x86_64</a>
            </td>
        </tr>
        
        <tr>
            <td class="pkg-name"><span class="extra">python-bcrypt 5.1.0-1</span></td>
            <td class="pkg-arch">
                <a href="/packages/extra/x86_64/python-bcrypt/"
                    title="Details for python-bcrypt [extra]">x86_64</a>
            </td>
        </tr>
        
        <tr>
            <td class="pkg-name"><span class="extra">go-task 3.55.0-1</span></td>
            <td class="pkg-arch">
                <a href="/packages/extra/x86_64/go-task/"
                    title="Details for go-task [extra]">x86_64</a>
            </td>
        </tr>
        
        <tr>
            <td class="pkg-name"><span class="extra">chawan 0.5.4-1</span></td>
            <td class="pkg-arch">
                <a href="/packages/extra/x86_64/chawan/"
                    title="Details for chawan [extra]">x86_64</a>
            </td>
        </tr>
        
        <tr>
            <td class="pkg-name"><span class="extra">openai-codex 0.173.0-1</span></td>
            <td class="pkg-arch">
                <a href="/packages/extra/x86_64/openai-codex/"
                    title="Details for openai-codex [extra]">x86_64</a>
            </td>
        </tr>
        
        <tr>
            <td class="pkg-name"><span class="extra-testing testing">maven 3.10.2-1</span></td>
            <td class="pkg-arch">
                <a href="/packages/extra-testing/any/maven/"
                    title="Details for maven [extra-testing]">any</a>
            </td>
        </tr>
        
        <tr>
            <td class="pkg-name"><span class="extra">chromium 158.0.8127.107-1</span></td>
            <td class="pkg-arch">
                <a href="/packages/extra/x86_64/chromium/"
                    title="Details for chromium [extra]">x86_64</a>
            </td>
        </tr>
        
        <tr>
            <td class="pkg-name"><span class="extra">treesheets 2.24.14-1</span></td>
            <td class="pkg-arch">
                <a href="/packages/extra/x86_64/treesheets/"
                    title="Details for treesheets [extra]">x86_64</a>
            </td>
        </tr>
        
        <tr>
            <td class="pkg-name"><span class="extra">timescaledb-old-upgrade 2.32.2-1</span></td>
            <td class="pkg-arch">
                <a href="/packages/extra/x86_64/timescaledb-old-upgrade/"
                    title="Details for timescaledb-old-upgrade [extra]">x86_64</a>
            </td>
        </tr>
        
        <tr>
            <td class="pkg-name"><span class="extra">timescaledb 2.32.2-1</span></td>
            <td class="pkg-arch">
                <a href="/packages/extra/x86_64/timescaledb/"
                    title="Details for timescaledb [extra]">x86_64</a>
            </td>
        </tr>
        
        <tr>
            <td class="pkg-name"><span class="extra">sheldon 0.8.6-1</span></td>
            <td class="pkg-arch">
                <a href="/packages/extra/x86_64/sheldon/"
                    title="Details for sheldon [extra]">x86_64</a>
            </td>
        </tr>
        
        <tr>
            <td class="pkg-name"><span class="extra">forgejo-runner 13.3.0-1</span></td>
            <td class="pkg-arch">
                <a href="/packages/extra/x86_64/forgejo-runner/"
                    title="Details for forgejo-runner [extra]">x86_64</a>
            </td>
        </tr>
        
        <tr>
            <td class="pkg-name"><span class="extra">apptainer 1.6.0-1</span></td>
            <td class="pkg-arch">
                <a href="/packages/extra/x86_64/apptainer/"
                    title="Details for apptainer [extra]">x86_64</a>
            </td>
        </tr>
        
        <tr>
            <td class="pkg-name"><span class="extra">python-soupsieve 4.1.4-1</span></td>
            <td class="pkg-arch">
                <a href="/packages/extra/any/python-soupsieve/"
                    title="Details for python-soupsieve [extra]">any</a>
            </td>
        </tr>
        
        <tr>
            <td class="pkg-name"><span class="extra">python-markdown2 2.5.6-1</span></td>
            <td class="pkg-arch">
                <a href="/packages/extra/any/python-markdown2/"
                    title="Details for python-markdown2 [extra]">any</a>
            </td>
        </tr>
        
    </table>
</div>
 
 
 
<div id="nav-sidebar" class="widget">
    <h4>Documentation</h4>
    <ul>
        <li><a href="https://wiki.archlinux.org/"
            title="Community documentation">Wiki</a></li>
        <li><a href="https://man.archlinux.org/"
            title="All manpages from Arch packages">Manual Pages</a></li>
        <li><a href="https://wiki.archlinux.org/title/Installation_guide"
            title="Installation guide">Installation Guide</a></li>
    </ul>
 
    <h4>Community</h4>
    <ul>
        <li><a href="https://lists.archlinux.org/"
            title="Community and developer mailing lists">Mailing Lists</a></li>
        <li><a href="https://wiki.archlinux.org/title/IRC_channels"
            title="Official and regional IRC communities">IRC Channels</a></li>
        <li><a href="https://planet.archlinux.org/"
            title="Arch in the blogosphere">Planet Arch</a></li>
        <li><a href="https://wiki.archlinux.org/title/International_communities"
            title="Arch communities in your native language">International Communities</a></li>
    </ul>
 
    <h4>Support</h4>
    <ul>
        <li><a href="/donate/" title="Help support Arch Linux">Donate</a></li>
        <li><a href="https://www.freewear.org/?page=list_items&amp;org=Archlinux"
            title="T-shirts">T-shirts via Freewear</a></li>
        <li><a href="https://www.hellotux.com/arch"
            title="T-shirts">T-shirts via HELLOTUX</a></li>
    </ul>
 
    <h4>Tools</h4>
    <ul>
        <li><a href="/mirrorlist/"
            title="Get a custom mirrorlist from our database">Mirrorlist Updater</a></li>
        <li><a href="/mirrors/"
            title="See a listing of all available mirrors">Mirror List</a></li>
        <li><a href="/mirrors/status/"
            title="Check the status of all known mirrors">Mirror Status</a></li>
    </ul>
 
    <h4>Development</h4>
    <ul>
        <li><a href="https://wiki.archlinux.org/title/Getting_involved"
            title="Getting involved">Getting involved</a></li>
        <li><a href="https://devblog.archlinux.page" title="Dev Blog">Dev Blog</a></li>
        <li><a href="https://gitlab.archlinux.org/archlinux/"
            title="Official Arch projects (git)">Projects in Git</a></li>
        <li><a href="https://rfc.archlinux.page"
            title="Arch Request for Comments">Request for Comments</a></li>
        <li><a href="/groups/"
            title="View the available package groups">Package Groups</a></li>
        <li><a href="/todo/"
            title="Developer Todo Lists">Todo Lists</a></li>
        <li><a href="/releng/releases/"
            title="Release Engineering ISO listing">ISO Release List</a></li>
        <li><a href="/visualize/"
            title="View visualizations">Visualizations</a></li>
        <li><a href="/packages/differences/"
            title="See differences in packages between available architectures">Differences Reports</a></li>
    </ul>
 
    <h4>People</h4>
    <ul>
        
        <li><a href="/people/developers/" title="More info about Developers">Developers</a></li>
        
        <li><a href="/people/package-maintainers/" title="More info about Package Maintainers">Package Maintainers</a></li>
        
        <li><a href="/people/support-staff/" title="More info about Support Staff">Support Staff</a></li>
        
        <li><a href="/people/developer-fellows/" title="More info about Developer Fellows">Developer Fellows</a></li>
        
        <li><a href="/people/package-maintainer-fellows/" title="More info about Package Maintainer Fellows">Package Maintainer Fellows</a></li>
        
        <li><a href="/people/support-staff-fellows/" title="More info about Support Staff Fellows">Support Staff Fellows</a></li>
        
        <li><a href="/master-keys/"
            title="Package/Database signing master keys">Signing Master Keys</a></li>
    </ul>
 
    <h4>More Resources</h4>
    <ul>
        <li><a href="https://wiki.archlinux.org/title/Arch_Linux_press_coverage"
            title="Arch Linux in the media">Press Coverage</a></li>
        <li><a href="/art/" title="Arch logos and other artwork for promotional use">Logos &amp; Artwork</a></li>
        <li><a href="/news/" title="News Archives">News Archives</a></li>
        <li><a href="/feeds/" title="Various RSS Feeds">RSS Feeds</a></li>
    </ul>
</div>
 
<div id="home-donate-button" class="widget">
    <a href="https://co.clickandpledge.com/Default.aspx?WID=47294">
        <img src="/static/click_and_pledge.png" alt="Donate via Click&amp;Pledge to Arch Linux" title="Donate via Click&amp;Pledge to Arch Linux"/>
    </a>
</div>
 
<div class="widget">
    <a href="https://www.hetzner.com" title="Dedicated Root Server, VPS &amp; Hosting - Hetzner Online GmbH">
        <img src="/static/hetzner_logo.png"
            title="" alt="Hetzner logo"/>
    </a>
 
    <a href="https://icons8.com/" title="Icons8">
        <img src="/static/icons8_logo.png"
            title="" alt="Icons8 logo"/>
    </a>
</div>
 
 
            </div>
        
        <div id="footer">
            <p>Copyright © 2002-2026 <a href="mailto:jvinet@zeroflux.org"
                title="Contact Judd Vinet">Judd Vinet</a>, <a href="mailto:aaron@archlinux.org"
                title="Contact Aaron Griffin">Aaron Griffin</a> and
                <a href="mailto:anthraxx@archlinux.org" title="Contact Levente Polyák">Levente Polyák</a>.</p>
 
            <p>The Arch Linux name and logo are recognized
            <a href="https://terms.archlinux.org/docs/trademark-policy/"
                title="Arch Linux Trademark Policy">trademarks</a>. Some rights reserved.</p>
 
            <p>The registered trademark Linux® is used pursuant to a sublicense from LMI,
            the exclusive licensee of Linus Torvalds, owner of the mark on a world-wide basis.</p>
        </div>
    </div>
    <script type="application/ld+json">
    {
       "@context": "http://schema.org",
       "@type": "WebSite",
       "url": "https://archlinux.org/",
       "potentialAction": {
         "@type": "SearchAction",
         "target": "https://archlinux.org/packages/?q={search_term}",
      * Connection #0 to host archlinux.org left intact
   "query-input": "required name=search_term"
       }
    }
    </script>
    
</body>
</html>
```
 
---
 
### A.2. Запит без захисту з'єднання
 
**Команда:**
 
```
curl -sv -m 20 http://neverssl.com > raw/a2-curl-http.txt 2>&1
cat raw/a2-curl-http.txt
```
 
**Вивід:**
 
```
* Host neverssl.com:80 was resolved.
* IPv6: 2600:1f13:37c:1400:ba21:7165:5fc7:736e
* IPv4: 34.223.124.45
*   Trying 34.223.124.45:80...
*   Trying [2600:1f13:37c:1400:ba21:7165:5fc7:736e]:80...
* Immediate connect fail for 2600:1f13:37c:1400:ba21:7165:5fc7:736e: Network is unreachable
* Connected to neverssl.com (34.223.124.45) port 80
> GET / HTTP/1.1
> Host: neverssl.com
> User-Agent: curl/8.5.0
> Accept: */*
> 
< HTTP/1.1 200 OK
< Date: Wed, 02 Dec 2026 06:49:49 GMT
< Server: Apache/2.4.68 ()
< Upgrade: h2,h2c
< Connection: Upgrade
< Last-Modified: Wed, 29 Jun 2022 00:23:33 GMT
< ETag: "f79-5e28b29d38e93"
< Accept-Ranges: bytes
< Content-Length: 3961
< Vary: Accept-Encoding
< Content-Type: text/html; charset=UTF-8
< 
{ [3961 bytes data]
* Connection #0 to host neverssl.com left intact
<html>
        <head>
                <title>NeverSSL - Connecting ... </title>
                <style>
                body {
                        font-family: Montserrat, helvetica, arial, sans-serif;
                        font-size: 16x;
                        color: #444444;
                        margin: 0;
                }
                h2 {
                        font-weight: 700;
                        font-size: 1.6em;
                        margin-top: 30px;
                }
                p {
                        line-height: 1.6em;
                }
                .container {
                        max-width: 650px;
                        margin: 20px auto 20px auto;
                        padding-left: 15px;
                        padding-right: 15px
                }
                .header {
                        background-color: #42C0FD;
                        color: #FFFFFF;
                        padding: 10px 0 10px 0;
                        font-size: 2.2em;
                }
                .notice {
                        background-color: red;
                        color: white;
                        padding: 10px 0 10px 0;
                        font-size: 1.25em;
                        animation: flash 4s infinite;
                }
                @keyframes flash {
                0% {
                        background-color: red;
                }
                50% {
                        background-color: #AA0000;
                }
                0% {
                        background-color: red;
                }
                }
                <!-- CSS from Mark Webster https://gist.github.com/markcwebster/9bdf30655cdd5279bad13993ac87c85d -->
                </style>
 
                <script>
                        var adjectives = [ 'cool' , 'calm' , 'relaxed', 'soothing', 'serene', 'slow',
                                                        'beautiful', 'wonderful', 'wonderous', 'fun', 'good',
                                                        'glowing', 'inner', 'grand', 'majestic', 'astounding',
                                                        'fine', 'splendid', 'transcendent', 'sublime', 'whole',
                                                        'unique', 'old', 'young', 'fresh', 'clear', 'shiny',
                                                        'shining', 'lush', 'quiet', 'bright', 'silver' ];
 
                        var nouns =       [ 'day', 'dawn', 'peace', 'smile', 'love', 'zen', 'laugh',
                                                        'yawn', 'poem', 'song', 'joke', 'verse', 'kiss', 'sunrise',
                                                        'sunset', 'eclipse', 'moon', 'rainbow', 'rain', 'plan',
                                                        'play', 'chart', 'birds', 'stars', 'pathway', 'secret',
                                                        'treasure', 'melody', 'magic', 'spell', 'light', 'morning'];
 
                        var prefix =
                                        // Choose 3 zen adjectives
                                        adjectives.sort(function(){return 0.5-Math.random()}).slice(-3).join('')
                                        +
                                        // Coupled with a zen noun
                                        nouns.sort(function(){return 0.5-Math.random()}).slice(-1).join('');
                        window.location.href = 'http://' + prefix + '.neverssl.com/online';
                </script>
        </head>
        <body>
        <noscript>
                <div class="notice">
                        <div class="container">
                                ⚠️ JavaScript appears to be disabled. NeverSSL's cache-busting works better if you enable JavaScript for <code>neverssl.com</code>.
                        </div>
                </div>
        </noscript>
        <div class="header">
                <div class="container">
                <h1>NeverSSL</h1>
                </div>
        </div>
        <div class="content">
        <div class="container">
 
        <h1 id="status"></h1>
        <script>document.querySelector("#status").textContent = "Connecting ...";</script>
        <noscript>
 
                <h2>What?</h2>
                <p>This website is for when you try to open Facebook, Google, Amazon, etc
                on a wifi network, and nothing happens. Type "http://neverssl.com"
                into your browser's url bar, and you'll be able to log on.</p>
 
                <h2>How?</h2>
                <p>neverssl.com will never use SSL (also known as TLS). No
                encryption, no strong authentication, no <a
                href="https://en.wikipedia.org/wiki/HTTP_Strict_Transport_Security">HSTS</a>,
                no HTTP/2.0, just plain old unencrypted HTTP and forever stuck in the dark
                ages of internet security.</p>
 
                <h2>Why?</h2>
                <p>Normally, that's a bad idea. You should always use SSL and secure
                encryption when possible. In fact, it's such a bad idea that most websites
                are now using https by default.</p>
 
                <p>And that's great, but it also means that if you're relying on
                poorly-behaved wifi networks, it can be hard to get online.  Secure
                browsers and websites using https make it impossible for those wifi
                networks to send you to a login or payment page. Basically, those networks
                can't tap into your connection just like attackers can't. Modern browsers
                are so good that they can remember when a website supports encryption and
                even if you type in the website name, they'll use https.</p>
 
                <p>And if the network never redirects you to this page, well as you can
                see, you're not missing much.</p>
 
        <a href="https://twitter.com/neverssl">Follow @neverssl</a>
 
        </noscript>
 
        </div>
        </div>
 
        </body>
</html>
```
 
---
 
### A.3. Запит до служби доменних імен
 
**Команда (перше виконання):**
 
```
dig archlinux.org | tee raw/a3-dig.txt
```
 
**Вивід:**
 
```
 
; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> archlinux.org
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 15094
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
 
;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
;; QUESTION SECTION:
;archlinux.org.                 IN      A
 
;; ANSWER SECTION:
archlinux.org.          60      IN      A       209.126.35.79
 
;; Query time: 21 msec
;; SERVER: 8.8.8.8#53(8.8.8.8) (UDP)
;; WHEN: Wed Dec 02 06:48:43 UTC 2026
;; MSG SIZE  rcvd: 58
 
```
 
**Команда (повторне виконання через 5–7 хвилин):**
 
```
dig archlinux.org | tee -a raw/a3-dig.txt
```
 
**Вивід:**
 
```
 
; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> archlinux.org
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 24145
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
 
;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
;; QUESTION SECTION:
;archlinux.org.                 IN      A
 
;; ANSWER SECTION:
archlinux.org.          27      IN      A       209.126.35.79
 
;; Query time: 16 msec
;; SERVER: 8.8.8.8#53(8.8.8.8) (UDP)
;; WHEN: Wed Dec 02 06:54:49 UTC 2026
;; MSG SIZE  rcvd: 58
 
```
 
**Зафіксовані значення:**
 
| Параметр | Перше виконання | Повторне виконання |
|---|---|---|
| Час виконання (год:хв:с, UTC) | 06:48:43 | 06:54:49 |
| IP-адреса | 209.126.35.79 | 209.126.35.79 |
| Значення TTL | 60 | 27 |
 
Між запитами пройшло 6 хв 6 с (366 с).
 
---
 
### A.4. Контрольний ресурс
 
**Команда:**
 
```
curl -sv -m 20 https://google.com > raw/a4-google.txt 2>&1
cat raw/a4-google.txt
```
 
**Вивід:**
 
```
* Host google.com:443 was resolved.
* IPv6: 2a00:1450:4001:c17::8a, 2a00:1450:4001:c17::71, 2a00:1450:4001:c17::66, 2a00:1450:4001:c17::65
* IPv4: 142.251.14.100, 142.251.14.139, 142.251.14.101, 142.251.14.113, 142.251.14.102, 142.251.14.138
*   Trying 142.251.14.100:443...
* Connected to google.com (142.251.14.100) port 443
* ALPN: curl offers h2,http/1.1
} [5 bytes data]
* TLSv1.3 (OUT), TLS handshake, Client hello (1):
} [512 bytes data]
*  CAfile: /etc/ssl/certs/ca-certificates.crt
*  CApath: /etc/ssl/certs
{ [5 bytes data]
* TLSv1.3 (IN), TLS handshake, Server hello (2):
{ [122 bytes data]
* TLSv1.3 (IN), TLS handshake, Encrypted Extensions (8):
{ [15 bytes data]
* TLSv1.3 (IN), TLS handshake, Certificate (11):
{ [3561 bytes data]
* TLSv1.3 (IN), TLS handshake, CERT verify (15):
{ [80 bytes data]
* TLSv1.3 (IN), TLS handshake, Finished (20):
{ [52 bytes data]
* TLSv1.3 (OUT), TLS change cipher, Change cipher spec (1):
} [1 bytes data]
* TLSv1.3 (OUT), TLS handshake, Finished (20):
} [52 bytes data]
* SSL connection using TLSv1.3 / TLS_AES_256_GCM_SHA384 / X25519 / id-ecPublicKey
* ALPN: server accepted h2
* Server certificate:
*  subject: CN=*.google.com
*  start date: Nov  3 08:26:50 2026 GMT
*  expire date: Jan 26 08:26:49 2027 GMT
*  subjectAltName: host "google.com" matched cert's "google.com"
*  issuer: C=US; O=Google Trust Services; CN=WE2
*  SSL certificate verify ok.
*   Certificate level 0: Public key type EC/prime256v1 (256/128 Bits/secBits), signed using ecdsa-with-SHA256
*   Certificate level 1: Public key type EC/prime256v1 (256/128 Bits/secBits), signed using ecdsa-with-SHA384
*   Certificate level 2: Public key type EC/secp384r1 (384/192 Bits/secBits), signed using ecdsa-with-SHA384
} [5 bytes data]
* using HTTP/2
* [HTTP/2] [1] OPENED stream for https://google.com/
* [HTTP/2] [1] [:method: GET]
* [HTTP/2] [1] [:scheme: https]
* [HTTP/2] [1] [:authority: google.com]
* [HTTP/2] [1] [:path: /]
* [HTTP/2] [1] [user-agent: curl/8.5.0]
* [HTTP/2] [1] [accept: */*]
} [5 bytes data]
> GET / HTTP/2
> Host: google.com
> User-Agent: curl/8.5.0
> Accept: */*
> 
{ [5 bytes data]
* TLSv1.3 (IN), TLS handshake, Newsession Ticket (4):
{ [282 bytes data]
* TLSv1.3 (IN), TLS handshake, Newsession Ticket (4):
{ [282 bytes data]
* old SSL session ID is stale, removing
{ [5 bytes data]
< HTTP/2 301 
< location: https://www.google.com/
< content-type: text/html; charset=UTF-8
< content-security-policy-report-only: object-src 'none';base-uri 'self';script-src 'nonce-hRVIxPwa3W0EW_Ilc9VkSQ' 'strict-dynamic' 'report-sample' 'unsafe-eval' 'unsafe-inline' https: http:;report-uri https://csp.withgoogle.com/csp/gws/other-hp
< date: Wed, 02 Dec 2026 06:49:56 GMT
< expires: Fri, 01 Jan 2027 06:49:56 GMT
< cache-control: public, max-age=2592000
< server: gws
< content-length: 220
< x-xss-protection: 0
< x-frame-options: SAMEORIGIN
< alt-svc: h3=":443"; ma=2592000,h3-29=":443"; ma=2592000
< 
{ [220 bytes data]
* Connection #0 to host google.com left intact
<HTML><HEAD><meta http-equiv="content-type" content="text/html;charset=utf-8">
<TITLE>301 Moved</TITLE></HEAD><BODY>
<H1>301 Moved</H1>
The document has moved
<A HREF="https://www.google.com/">here</A>.
</BODY></HTML>
```
 
---
 
### A.5. Ресурси з некоректною конфігурацією сертифіката
 
**Випадок 1: expired**
 
**Команда:**
 
```
curl -sv -m 20 https://expired.badssl.com > raw/a5-expired.txt 2>&1
cat raw/a5-expired.txt
```
 
**Вивід:**
 
```
* Host expired.badssl.com:443 was resolved.
* IPv6: (none)
* IPv4: 104.154.89.105
*   Trying 104.154.89.105:443...
* Connected to expired.badssl.com (104.154.89.105) port 443
* ALPN: curl offers h2,http/1.1
} [5 bytes data]
* TLSv1.3 (OUT), TLS handshake, Client hello (1):
} [512 bytes data]
*  CAfile: /etc/ssl/certs/ca-certificates.crt
*  CApath: /etc/ssl/certs
{ [5 bytes data]
* TLSv1.3 (IN), TLS handshake, Server hello (2):
{ [108 bytes data]
* TLSv1.2 (IN), TLS handshake, Certificate (11):
{ [4323 bytes data]
* TLSv1.2 (OUT), TLS alert, certificate expired (557):
} [2 bytes data]
* SSL certificate problem: certificate has expired
* Closing connection
```
 
**Випадок 2: wrong.host**
 
**Команда:**
 
```
curl -sv -m 20 https://wrong.host.badssl.com > raw/a5-wrong-host.txt 2>&1
cat raw/a5-wrong-host.txt
```
 
**Вивід:**
 
```
* Host wrong.host.badssl.com:443 was resolved.
* IPv6: (none)
* IPv4: 104.154.89.105
*   Trying 104.154.89.105:443...
* Connected to wrong.host.badssl.com (104.154.89.105) port 443
* ALPN: curl offers h2,http/1.1
} [5 bytes data]
* TLSv1.3 (OUT), TLS handshake, Client hello (1):
} [512 bytes data]
*  CAfile: /etc/ssl/certs/ca-certificates.crt
*  CApath: /etc/ssl/certs
{ [5 bytes data]
* TLSv1.3 (IN), TLS handshake, Server hello (2):
{ [108 bytes data]
* TLSv1.2 (IN), TLS handshake, Certificate (11):
{ [4085 bytes data]
* TLSv1.2 (IN), TLS handshake, Server key exchange (12):
{ [333 bytes data]
* TLSv1.2 (IN), TLS handshake, Server finished (14):
{ [4 bytes data]
* TLSv1.2 (OUT), TLS handshake, Client key exchange (16):
} [70 bytes data]
* TLSv1.2 (OUT), TLS change cipher, Change cipher spec (1):
} [1 bytes data]
* TLSv1.2 (OUT), TLS handshake, Finished (20):
} [16 bytes data]
* TLSv1.2 (IN), TLS handshake, Finished (20):
{ [16 bytes data]
* SSL connection using TLSv1.2 / ECDHE-RSA-AES128-GCM-SHA256 / prime256v1 / rsaEncryption
* ALPN: server accepted http/1.1
* Server certificate:
*  subject: CN=*.badssl.com
*  start date: Dec  1 20:02:53 2026 GMT
*  expire date: Mar  1 20:02:52 2027 GMT
*  subjectAltName does not match wrong.host.badssl.com
* SSL: no alternative certificate subject name matches target host name 'wrong.host.badssl.com'
* Closing connection
} [5 bytes data]
* TLSv1.2 (OUT), TLS alert, close notify (256):
} [2 bytes data]
```
 
**Випадок 3: self-signed**
 
**Команда:**
 
```
curl -sv -m 20 https://self-signed.badssl.com > raw/a5-self-signed.txt 2>&1
cat raw/a5-self-signed.txt
```
 
**Вивід:**
 
```
* Host self-signed.badssl.com:443 was resolved.
* IPv6: (none)
* IPv4: 104.154.89.105
*   Trying 104.154.89.105:443...
* Connected to self-signed.badssl.com (104.154.89.105) port 443
* ALPN: curl offers h2,http/1.1
} [5 bytes data]
* TLSv1.3 (OUT), TLS handshake, Client hello (1):
} [512 bytes data]
*  CAfile: /etc/ssl/certs/ca-certificates.crt
*  CApath: /etc/ssl/certs
{ [5 bytes data]
* TLSv1.3 (IN), TLS handshake, Server hello (2):
{ [108 bytes data]
* TLSv1.2 (IN), TLS handshake, Certificate (11):
{ [903 bytes data]
* TLSv1.2 (OUT), TLS alert, unknown CA (560):
} [2 bytes data]
* SSL certificate problem: self-signed certificate
* Closing connection
```
 
Альтернативний спосіб із `--resolve` не використовувався: усі три піддомени `badssl.com` були доступні.
 
---
 
## Частина B. Власна модель рівнів
 
**Кількість виділених груп:** 5
 
| № | Назва групи (власне формулювання) | Рядки виводу, віднесені до групи | Обґрунтування |
|---|---|---|---|
| 1 | Вміст сторінки | A.1: `<!DOCTYPE html>`, `<html lang="en">`, `<title>Arch Linux</title>`; A.2: `<title>NeverSSL - Connecting ... </title>`; A.4: `<TITLE>301 Moved</TITLE>` | Це те, заради чого робився запит і що бачить користувач. Тіло починається після порожнього рядка `< ` |
| 2 | Запит і відповідь у вигляді HTTP | A.1: `> GET / HTTP/2`, `> Host: archlinux.org`, `< HTTP/2 200`, `< server: nginx`, `< content-type: text/html; charset=utf-8`; A.2: `> GET / HTTP/1.1`, `< HTTP/1.1 200 OK`; A.4: `< HTTP/2 301`, `< location: https://www.google.com/` | Читабельний обмін «прошу сторінку / відповідаю кодом і метаданими». Це єдина частина, яка є і в HTTP (A.2), і в HTTPS |
| 3 | Захищений канал і перевірка довіри | A.1: `* TLSv1.3 (OUT), TLS handshake, Client hello (1):`, `* SSL connection using TLSv1.3 / TLS_AES_256_GCM_SHA384 / X25519 / id-ecPublicKey`, `*  subject: CN=archlinux.org`, `*  expire date: Jan  8 14:31:57 2027 GMT`, `*  SSL certificate verify ok.`; A.5: `* SSL certificate problem: certificate has expired`, `* SSL: no alternative certificate subject name matches target host name 'wrong.host.badssl.com'`, `* SSL certificate problem: self-signed certificate` | У A.2 (HTTP) цих рядків немає, тож це окремий етап. Тут домовляються про шифр і вирішують, чи довіряти сертифікату. Відмова на цьому етапі (A.5) обриває з'єднання до появи HTTP |
| 4 | Підключення до сервера | A.1: `*   Trying 209.126.35.79:443...`, `* Connected to archlinux.org (209.126.35.79) port 443`; A.2: `*   Trying [2600:1f13:37c:1400:ba21:7165:5fc7:736e]:80...`, `* Immediate connect fail for 2600:1f13:37c:1400:ba21:7165:5fc7:736e: Network is unreachable` | Сервер уже вказано IP-адресою, іде встановлення з'єднання з конкретним портом. Це видно і для невдалої спроби (IPv6 у A.2) |
| 5 | Пошук адреси за іменем | A.1: `* Host archlinux.org:443 was resolved.`, `* IPv6: 2604:cac0:a104:d::3`, `* IPv4: 209.126.35.79`; A.3: `archlinux.org.          60      IN      A       209.126.35.79`, `;; SERVER: 8.8.8.8#53(8.8.8.8) (UDP)` | Без перетворення імені на адресу неможливі групи 4-1. У A.3 це видно окремо, разом із TTL (60 → 27) |
 
*Групи впорядковано від найближчої до користувача (№ 1) до найближчої до апаратного забезпечення.*
 
**Рядки, які не вдалося віднести до жодної групи:**
 
| Рядок виводу | Причина утруднення |
|---|---|
| `* ALPN: curl offers h2,http/1.1` | Це вибір версії HTTP, але відбувається всередині TLS-рукостискання, тобто на межі груп 2 і 3 |
| `* old SSL session ID is stale, removing` | Незрозуміло, чи це частина захищеного каналу, чи внутрішній стан curl |
| `* Connection #0 to host archlinux.org left intact` | Стосується стану з'єднання вже після обміну, окремої групи для завершення я не виділяла |
| `} [5 bytes data]`, `{ [265 bytes data]` | Службові позначки curl про кількість байтів, а не подія взаємодії клієнта й сервера |
 
---
 
## Контрольні питання
 
**1. Скільки рядків діагностичного виводу передує отриманню даних сторінки (завдання A.1)?**
 
> До першого рядка тіла (`<!DOCTYPE html>`) у файлі a1 передує 78 рядків. З них 40 починаються з `*`, 5 з `>`, 16 з `<`, ще 17 службових рядків `{` / `}`. До першого рядка відповіді `< HTTP/2 200` передує 61 рядок.
 
**2. Які рядки наявні у виводі A.1 і відсутні у виводі A.2? Чим це зумовлено?**
 
> У A.1 є всі рядки про TLS: `Client hello`, `Server hello`, `Encrypted Extensions`, `Certificate`, `CERT verify`, `Finished`, `SSL connection using TLSv1.3 / TLS_AES_256_GCM_SHA384`, а також `ALPN`, `Server certificate:` з полями `subject`, `start date`, `expire date`, `issuer`, `SSL certificate verify ok.`, рядки `[HTTP/2] [1] ...`, `CAfile` і `CApath`. У A.2 їх немає, бо запит ішов на `http://` і порт 80, без шифрування та перевірки сертифіката. Навпаки, у A.2 є рядок `Immediate connect fail for 2600:...: Network is unreachable`, якого немає в A.1.
 
**3. Звідки у виводі з'явилося значення `443`, якщо його не було вказано в адресі?**
 
> Схема `https://` за замовчуванням означає порт 443, і curl підставляє його сам (`Host archlinux.org:443 was resolved.`). Для `http://` у A.2 він узяв порт 80 (`Host neverssl.com:80 was resolved.`).
 
**4. Як змінилося значення TTL між двома запитами (A.3)? Що означає це число?**
 
> Перше значення було 60 (06:48:43 UTC), друге 27 (06:54:49 UTC). TTL це залишок часу в секундах, протягом якого резолвер (тут 8.8.8.8) може віддавати запис зі свого кешу, не питаючи авторитетний сервер. Між запитами минуло 366 с, що більше за початковий TTL 60 с, тому запис у кеші встиг згоріти й оновитися, і другий запит потрапив уже в новий цикл кешу. Тому різниця (33 с) не дорівнює реальному часу між запитами. IP-адреса не змінилася (209.126.35.79).
 
**5. Чим відрізняються між собою три причини помилок із завдання A.5? Сформулювати кожну однією фразою.**
 
| Випадок | Причина недовіри |
|---|---|
| `expired` | Сертифікат справжній, але строк його дії минув. |
| `wrong.host` | Сертифікат чинний, але виданий на інше ім'я (`*.badssl.com`), яке не збігається з `wrong.host.badssl.com` в адресі. |
| `self-signed` | Сертифікат підписав сам його власник, а не довірений центр сертифікації (`unknown CA`). |
 
**6. Три рядки з власних виводів, про які не йшлося на лекції 1:**
 
| № | Рядок виводу | Джерело (номер завдання) |
|---|---|---|
| 1 | `* old SSL session ID is stale, removing` | A.1 |
| 2 | `< x-cache-status: HIT` | A.1 |
| 3 | `* Immediate connect fail for 2600:1f13:37c:1400:ba21:7165:5fc7:736e: Network is unreachable` | A.2 |
 
---
 
## Висновки
 
**D.1. Що виявилося неочікуваним.** У A.1 curl отримав і IPv6, і IPv4 (`* IPv6: 2604:cac0:a104:d::3`, `* IPv4: 209.126.35.79`), але підключався лише до IPv4 (`*   Trying 209.126.35.79:443...`). У A.2 він пробував обидві адреси, і IPv6 не спрацював (`Network is unreachable`), хоча з'єднання з IPv4 уже було. Ще несподівано, що TTL за 366 секунд упав лише з 60 до 27: запис у кеші 8.8.8.8 за цей час оновився. Також звичайний HTTP-сервер у A.2 відповів заголовком `< Upgrade: h2,h2c`, хоча шифрування не використовував.
 
**D.2. Чому така кількість груп.** Я виділила 5 груп, бо у виводі A.1 видно п'ять різних видів рядків: ім'я перетворюється на адресу, відбувається підключення, узгоджується захищений канал із перевіркою сертифіката, іде обмін HTTP, приходить сторінка. Порівняння з A.2 показало, що TLS є окремим етапом: його можна прибрати, а решта лишається. Якщо б `ALPN` виявився окремою подією, а не частиною рукостискання, я виділила б шосту групу «вибір протоколу». Якби перевірка сертифіката не мала власних помилок (A.5), я б об'єднала її з TLS-рукостисканням, а вона обривала з'єднання окремо.
 
**D.3. Питання без відповіді.** За яким правилом curl у A.1 обирає IPv4 і не пробує IPv6, а в A.2 пробує обидві адреси.
 
---
## Використання штучного інтелекту

**Факт використання:** використано

**Установлений рівень для цієї роботи:** Р3 — ШІ як співвиконавець

**Фактичний рівень використання:** Р___ 

### Використані системи

| Система | Версія або модель | Період використання |
|---|---|---|
| Claude | Claude Sonnet 5.5 | 30.11.2026 |

### Промпти

| № | Розділ роботи | Текст промпта |
|---|---|---|
| 1 | Усі частини, планування | детально поясни як виконувати цю пр |
| 2 | Усі частини | я заплуталася, поясни поетапно |
| 3 | Висновки | напиши висновок |

### Дії з отриманим результатом

| № промпта | Що перевірено | Що змінено | Що відхилено і чому |
|---|---|---|---|
| 1 | Звірила загальний план виконання практичної роботи та пояснення ALPN і вибору версії HTTP із власними рядками з A.1, A.2, A.4 | Адаптувала порядок дій під власні умови виконання та додала `-s -m 20` до `curl` | Загальні припущення щодо мережі, які не збіглися з реальними виводами в Killercoda |
| 2 | Звірила поетапні пояснення та аналіз з'єднань із фактичними виводами команд у Killercoda (таймаути, відсутність IPv6) | Перезапустила сесію після таймауту в A.2 та використала виводи другої сесії з ключами `curl -sv -m 20` | Припущення про роботу через IPv6, оскільки фактичний вивід показав `Network is unreachable` |
| 3 | Звірила проєкт висновку з результатами виконання завдань і зафіксованими помилками (зокрема `* SSL certificate problem: ...` у A.5) | Переписала висновок своїми словами та узгодила з примітками виконавця (зокрема щодо відсутності завершального рядка `curl: (60)` через ключ `-s`) | Загальні формулювання у чернетці висновку, які не відповідали реальним результатам роботи |


### Підтвердження

Підтверджую, що всі наведені в цьому звіті виводи команд отримано мною особисто внаслідок фактичного виконання відповідних дій, а відомості цього розділу є повними та достовірними.

---

## Примітки виконавця

- У PDF вказано `curl -v`. Я виконувала `curl -sv -m 20`: `-s` прибирає індикатор прогресу, `-m 20` обмежує час очікування 20 секундами. Через `-s` у файлах немає завершального рядка `curl: (60) ...` для A.5, причина помилки видна в рядках `* SSL certificate problem: ...`.
- Перший запуск A.2 (у попередній сесії Killercoda, без `-s -m`) завершився помилкою `Connection timed out` через 135 с, тож я відкрила нову сесію й повторила всі команди. У звіт включено виводи другої сесії.
- У Killercoda немає IPv6 (`Network is unreachable`), тому curl використовує IPv4.
