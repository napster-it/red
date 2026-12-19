└─$ nmap -sT -Pn -p 25,587,993,995 --script smtp-commands mail.managesarl.com
Starting Nmap 7.991 ( https://nmap.org ) at 2026-12-16 21:43 +0000
Warning: Hostname mail.managesarl.com resolves to 2 IPs. Using 67.215.15.226.
Nmap scan report for mail.managesarl.com (67.215.15.226)
Host is up.
Other addresses for mail.managesarl.com (not scanned): 64:ff9b::43d7:fe2
rDNS record for 67.215.15.226: vigerweb.whc.ca

PORT    STATE    SERVICE
25/tcp  filtered smtp
587/tcp filtered submission
993/tcp filtered imaps
995/tcp filtered pop3s

Nmap done: 1 IP address (1 host up) scanned in 3.39 seconds

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32]
└─$ kill
kill: usage: kill [-s sigspec | -n signum | -sigspec] pid | jobspec ... or kill -l [sigspec]

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32]
└─$ exit
logout
PS C:\WINDOWS\system32> wsl -d kali-linux
┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32]
└─$ sudo apt install -y nodejs
[sudo] password for rednapster:
Sorry, try again.
[sudo] password for rednapster:
The following packages were automatically installed and are no longer required:
  libperl5.40            libpython3.13-stdlib   perl-modules-5.40  python3.13-minimal
  libpython3.13-minimal  openssh-client-gssapi  python3.13
Use 'sudo apt autoremove' to remove them.

Installing:
  nodejs

Installing dependencies:
  libada-url0-3      libsimdjson33        node-brace-expansion  node-lru-cache  node-undici
  libhdr-histogram6  libsimdutf35         node-corepack         node-minimatch  node-xtend
  libllhttp9.4       node-acorn           node-debug            node-ms         nodejs-doc
  libnode137         node-balanced-match  node-llhttp           node-semver

Suggested packages:
  npm

Summary:
  Upgrading: 0, Installing: 20, Removing: 0, Not Upgrading: 1
  Download size: 26.3 MB
  Space needed: 110 MB / 1,015 GB available

Get:4 http://http.kali.org/kali kali-last-snapshot/main amd64 libllhttp9.4 amd64 9.4.4+~cs12.11.9-2 [30.5 kB]
Get:2 http://http.kali.org/kali kali-last-snapshot/main amd64 libada-url0-3 amd64 3.4.4-1+b1 [217 kB]
Get:7 http://http.kali.org/kali kali-last-snapshot/main amd64 nodejs amd64 24.22.2+dfsg+~cs24.19.2-1 [402 kB]
Get:3 http://http.kali.org/kali kali-last-snapshot/main amd64 libhdr-histogram6 amd64 0.11.8-4+b2 [20.6 kB]
Get:8 http://kali.download/kali kali-last-snapshot/main amd64 node-xtend all 4.0.2-3 [3,932 B]Get:10 http://kali.download/kali kali-last-snapshot/main amd64 node-balanced-match all 2.0.0-1 [4,872 B]
Get:11 http://http.kali.org/kali kali-last-snapshot/main amd64 node-brace-expansion all 2.1.7+~1.1.2-1 [10.7 kB]
Get:12 http://kali.download/kali kali-last-snapshot/main amd64 node-minimatch all 9.0.7-2 [53.0 kB]
Get:13 http://http.kali.org/kali kali-last-snapshot/main amd64 node-ms all 2.1.3+~cs0.7.31-3 [5,648 B]
Get:14 http://http.kali.org/kali kali-last-snapshot/main amd64 node-debug all 4.4.3+~4.1.13-1 [16.3 kB]
Get:16 http://http.kali.org/kali kali-last-snapshot/main amd64 node-semver all 7.7.4+~cs9.7.4-2 [52.7 kB]
Get:17 http://http.kali.org/kali kali-last-snapshot/main amd64 node-llhttp all 9.4.4+~cs12.11.9-2 [158 kB]
Get:18 http://http.kali.org/kali kali-last-snapshot/main amd64 node-undici all 8.12.4+dfsg+~cs3.2.5-1 [571 kB]
Get:1 http://http.kali.org/kali kali-last-snapshot/main amd64 libsimdutf35 amd64 9.3.0+really9.1.2-1 [150 kB]
Get:19 http://http.kali.org/kali kali-last-snapshot/main amd64 libnode137 amd64 24.22.2+dfsg+~cs24.19.2-1 [16.5 MB]
Get:5 http://mirror.randhost.com/kali kali-last-snapshot/main amd64 libsimdjson33 amd64 4.6.11-1 [82.6 kB]
Get:6 http://mirror.randhost.com/kali kali-last-snapshot/main amd64 node-corepack all 0.35.0-2 [106 kB]
Get:9 http://http.kali.org/kali kali-last-snapshot/main amd64 node-acorn all 8.17.0+ds+~cs28.27.25-1 [140 kB]
Get:15 http://mirror.randhost.com/kali kali-last-snapshot/main amd64 node-lru-cache all 11.2.7-7 [64.0 kB]
Get:20 http://http.kali.org/kali kali-last-snapshot/main amd64 nodejs-doc all 24.22.2+dfsg+~cs24.19.2-1 [7,702 kB]
Fetched 26.3 MB in 15s (1,770 kB/s)
Selecting previously unselected package libsimdutf35:amd64.
(Reading database… 265473 files and directories currently installed.)
Preparing to unpack …/00-libsimdutf35_9.3.0+really9.1.2-1_amd64.deb…
Unpacking libsimdutf35:amd64 (9.3.0+really9.1.2-1)…
Selecting previously unselected package libada-url0-3:amd64.
Preparing to unpack …/01-libada-url0-3_3.4.4-1+b1_amd64.deb…
Unpacking libada-url0-3:amd64 (3.4.4-1+b1)…
Selecting previously unselected package libhdr-histogram6:amd64.
Preparing to unpack …/02-libhdr-histogram6_0.11.8-4+b2_amd64.deb…
Unpacking libhdr-histogram6:amd64 (0.11.8-4+b2)…
Selecting previously unselected package libllhttp9.4:amd64.
Preparing to unpack …/03-libllhttp9.4_9.4.4+~cs12.11.9-2_amd64.deb…
Unpacking libllhttp9.4:amd64 (9.4.4+~cs12.11.9-2)…
Selecting previously unselected package libsimdjson33:amd64.
Preparing to unpack …/04-libsimdjson33_4.6.11-1_amd64.deb…
Unpacking libsimdjson33:amd64 (4.6.11-1)…
Selecting previously unselected package node-corepack.
Preparing to unpack …/05-node-corepack_0.35.0-2_all.deb…
Unpacking node-corepack (0.35.0-2)…
Selecting previously unselected package nodejs.
Preparing to unpack …/06-nodejs_24.22.2+dfsg+~cs24.19.2-1_amd64.deb…
Unpacking nodejs (24.22.2+dfsg+~cs24.19.2-1)…
Selecting previously unselected package node-xtend.
Preparing to unpack …/07-node-xtend_4.0.2-3_all.deb…
Unpacking node-xtend (4.0.2-3)…
Selecting previously unselected package node-acorn.
Preparing to unpack …/08-node-acorn_8.17.0+ds+~cs28.27.25-1_all.deb…
Unpacking node-acorn (8.17.0+ds+~cs28.27.25-1)…
Selecting previously unselected package node-balanced-match.
Preparing to unpack …/09-node-balanced-match_2.0.0-1_all.deb…
Unpacking node-balanced-match (2.0.0-1)…
Selecting previously unselected package node-brace-expansion.
Preparing to unpack …/10-node-brace-expansion_2.1.7+~1.1.2-1_all.deb…
Unpacking node-brace-expansion (2.1.7+~1.1.2-1)…
Selecting previously unselected package node-minimatch.
Preparing to unpack …/11-node-minimatch_9.0.7-2_all.deb…
Unpacking node-minimatch (9.0.7-2)…
Selecting previously unselected package node-ms.
Preparing to unpack …/12-node-ms_2.1.3+~cs0.7.31-3_all.deb…
Unpacking node-ms (2.1.3+~cs0.7.31-3)…
Selecting previously unselected package node-debug.
Preparing to unpack …/13-node-debug_4.4.3+~4.1.13-1_all.deb…
Unpacking node-debug (4.4.3+~4.1.13-1)…
Selecting previously unselected package node-lru-cache.
Preparing to unpack …/14-node-lru-cache_11.2.7-7_all.deb…
Unpacking node-lru-cache (11.2.7-7)…
Selecting previously unselected package node-semver.
Preparing to unpack …/15-node-semver_7.7.4+~cs9.7.4-2_all.deb…
Unpacking node-semver (7.7.4+~cs9.7.4-2)…
Selecting previously unselected package node-llhttp.
Preparing to unpack …/16-node-llhttp_9.4.4+~cs12.11.9-2_all.deb…
Unpacking node-llhttp (9.4.4+~cs12.11.9-2)…
Selecting previously unselected package node-undici.
Preparing to unpack …/17-node-undici_8.12.4+dfsg+~cs3.2.5-1_all.deb…
Unpacking node-undici (8.12.4+dfsg+~cs3.2.5-1)…
Selecting previously unselected package libnode137:amd64.
Preparing to unpack …/18-libnode137_24.22.2+dfsg+~cs24.19.2-1_amd64.deb…
Unpacking libnode137:amd64 (24.22.2+dfsg+~cs24.19.2-1)…
Selecting previously unselected package nodejs-doc.
Preparing to unpack …/19-nodejs-doc_24.22.2+dfsg+~cs24.19.2-1_all.deb…
Unpacking nodejs-doc (24.22.2+dfsg+~cs24.19.2-1)…
Setting up node-lru-cache (11.2.7-7)…
Setting up libllhttp9.4:amd64 (9.4.4+~cs12.11.9-2)…
Setting up libsimdutf35:amd64 (9.3.0+really9.1.2-1)…
Setting up libhdr-histogram6:amd64 (0.11.8-4+b2)…
Setting up node-balanced-match (2.0.0-1)…
Setting up node-brace-expansion (2.1.7+~1.1.2-1)…
Setting up libsimdjson33:amd64 (4.6.11-1)…
Setting up nodejs-doc (24.22.2+dfsg+~cs24.19.2-1)…
Setting up libada-url0-3:amd64 (3.4.4-1+b1)…
Setting up node-minimatch (9.0.7-2)…
Setting up node-xtend (4.0.2-3)…
Setting up node-acorn (8.17.0+ds+~cs28.27.25-1)…
Setting up node-ms (2.1.3+~cs0.7.31-3)…
Setting up node-corepack (0.35.0-2)…
Setting up libnode137:amd64 (24.22.2+dfsg+~cs24.19.2-1)…
Setting up node-debug (4.4.3+~4.1.13-1)…
Setting up nodejs (24.22.2+dfsg+~cs24.19.2-1)…
update-alternatives: using /usr/bin/nodejs to provide /usr/bin/js (js) in auto mode
Setting up node-semver (7.7.4+~cs9.7.4-2)…
Setting up node-llhttp (9.4.4+~cs12.11.9-2)…
Setting up node-undici (8.12.4+dfsg+~cs3.2.5-1)…
Processing triggers for libc-bin (2.43-8)…

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32]
└─$ playwright install chromium --with-deps
Command 'playwright' not found, but can be installed with:
sudo apt install node-playwright


┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32]
└─$

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32]
└─$ playwright install chromium --with-deps
Command 'playwright' not found, but can be installed with:
sudo apt install node-playwright

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32]
└─$ sudo apt install -y nodejs
nodejs is already the newest version (24.22.2+dfsg+~cs24.19.2-1).
The following packages were automatically installed and are no longer required:
  libperl5.40            libpython3.13-stdlib   perl-modules-5.40  python3.13-minimal
  libpython3.13-minimal  openssh-client-gssapi  python3.13
Use 'sudo apt autoremove' to remove them.

Summary:
  Upgrading: 0, Installing: 0, Removing: 0, Not Upgrading: 1

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32]
└─$ python3 -m playwright install chromium
node:internal/modules/cjs/loader:1568
  throw err;
  ^

Error: Cannot find module '/usr/share/nodejs/playwright/cli.js'
    at Module._resolveFilename (node:internal/modules/cjs/loader:1564:15)
    at wrapResolveFilename (node:internal/modules/cjs/loader:1118:27)
    at defaultResolveImplForCJSLoading (node:internal/modules/cjs/loader:1142:10)
    at resolveForCJSWithHooks (node:internal/modules/cjs/loader:1169:12)
    at Module._load (node:internal/modules/cjs/loader:1341:5)
    at wrapModuleLoad (node:internal/modules/cjs/loader:261:19)
    at Module.executeUserEntryPoint [as runMain] (node:internal/modules/run_main:154:5)
    at node:internal/main/run_main_module:33:47 {
  code: 'MODULE_NOT_FOUND',
  requireStack: []
}

Node.js v24.22.2

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32]
└─$ sudo python3 -m playwright install-deps chromium
node:internal/modules/cjs/loader:1568
  throw err;
  ^

Error: Cannot find module '/usr/share/nodejs/playwright/cli.js'
    at Module._resolveFilename (node:internal/modules/cjs/loader:1564:15)
    at wrapResolveFilename (node:internal/modules/cjs/loader:1118:27)
    at defaultResolveImplForCJSLoading (node:internal/modules/cjs/loader:1142:10)
    at resolveForCJSWithHooks (node:internal/modules/cjs/loader:1169:12)
    at Module._load (node:internal/modules/cjs/loader:1341:5)
    at wrapModuleLoad (node:internal/modules/cjs/loader:261:19)
    at Module.executeUserEntryPoint [as runMain] (node:internal/modules/run_main:154:5)
    at node:internal/main/run_main_module:33:47 {
  code: 'MODULE_NOT_FOUND',
  requireStack: []
}

Node.js v24.22.2

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32]
└─$ python3 -m venv ~/pwenv

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32]
└─$ ~/pwenv/bin/pip install playwright
Collecting playwright
  Downloading playwright-1.66.0-py3-none-manylinux1_x86_64.whl.metadata (3.9 kB)
Collecting greenlet<4.0.0,>=3.1.1 (from playwright)
  Downloading greenlet-3.5.6-cp314-cp314-manylinux_2_24_x86_64.manylinux_2_28_x86_64.whl.metadata (3.8 kB)
Downloading playwright-1.66.0-py3-none-manylinux1_x86_64.whl (54.5 MB)
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 54.5/54.5 MB 4.2 MB/s  0:00:13
Downloading greenlet-3.5.6-cp314-cp314-manylinux_2_24_x86_64.manylinux_2_28_x86_64.whl (670 kB)
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 670.8/670.8 kB 3.5 MB/s  0:00:00
Installing collected packages: greenlet, playwright
Successfully installed greenlet-3.5.6 playwright-1.66.0

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32]
└─$ ~/pwenv/bin/playwright install chromium --with-deps
BEWARE: your OS is not officially supported by Playwright; installing dependencies for ubuntu24.04-x64 as a fallback.
Installing dependencies...
Switching to root user to install dependencies...
Get:1 http://kali.download/kali kali-last-snapshot InRelease [34.0 kB]
Fetched 34.0 kB in 20s (1,671 B/s)
Reading package lists... Done
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
libasound2t64 is already the newest version (1.2.16.1-2).
libasound2t64 set to manually installed.
libatk-bridge2.0-0t64 is already the newest version (2.62.2-1).
libatk-bridge2.0-0t64 set to manually installed.
libatk1.0-0t64 is already the newest version (2.62.2-1).
libatk1.0-0t64 set to manually installed.
libatspi2.0-0t64 is already the newest version (2.62.2-1).
libatspi2.0-0t64 set to manually installed.
libcairo2 is already the newest version (1.18.4-3+b1).
libcairo2 set to manually installed.
libcups2t64 is already the newest version (2.4.20-3).
libcups2t64 set to manually installed.
libdbus-1-3 is already the newest version (1.16.4-1).
libdbus-1-3 set to manually installed.
libdrm2 is already the newest version (2.4.134-3).
libdrm2 set to manually installed.
libgbm1 is already the newest version (26.2.7-1).
libgbm1 set to manually installed.
libglib2.0-0t64 is already the newest version (2.90.1-2).
libglib2.0-0t64 set to manually installed.
libnspr4 is already the newest version (2:4.41-1).
libnspr4 set to manually installed.
libnss3 is already the newest version (2:3.134-1).
libnss3 set to manually installed.
libpango-1.0-0 is already the newest version (1.58.2-1).
libpango-1.0-0 set to manually installed.
libx11-6 is already the newest version (2:1.8.14-1).
libx11-6 set to manually installed.
libxcb1 is already the newest version (1.17.0-2+b2).
libxcb1 set to manually installed.
libxcomposite1 is already the newest version (1:0.4.6-1+b2).
libxcomposite1 set to manually installed.
libxdamage1 is already the newest version (1:1.1.7-1+b1).
libxdamage1 set to manually installed.
libxext6 is already the newest version (2:1.3.4-1+b4).
libxext6 set to manually installed.
libxfixes3 is already the newest version (1:6.0.0-2+b5).
libxfixes3 set to manually installed.
libxkbcommon0 is already the newest version (1.13.1-1).
libxkbcommon0 set to manually installed.
libxrandr2 is already the newest version (2:1.5.4-1+b4).
libxrandr2 set to manually installed.
libfontconfig1 is already the newest version (2.17.1-5).
libfontconfig1 set to manually installed.
libfreetype6 is already the newest version (2.15.0+dfsg-1).
libfreetype6 set to manually installed.
fonts-liberation is already the newest version (1:2.1.5-3).
fonts-liberation set to manually installed.
fonts-freefont-ttf is already the newest version (20211204+svn4273-6).
fonts-freefont-ttf set to manually installed.
Solving dependencies... Done
The following packages were automatically installed and are no longer required:
  libperl5.40 libpython3.13-minimal libpython3.13-stdlib openssh-client-gssapi
  perl-modules-5.40 python3.13 python3.13-minimal
Use 'sudo apt autoremove' to remove them.
The following additional packages will be installed:
  libfontenc1 libunwind8 libxfont2 x11-xkb-utils xfonts-encodings xfonts-utils
  xserver-common
Recommended packages:
  fonts-ipafont-mincho fonts-tlwg-loma xfonts-base
The following NEW packages will be installed:
  fonts-ipafont-gothic fonts-noto-color-emoji fonts-tlwg-loma-otf fonts-unifont
  fonts-wqy-zenhei libfontenc1 libunwind8 libxfont2 x11-xkb-utils xfonts-cyrillic
  xfonts-encodings xfonts-scalable xfonts-utils xserver-common xvfb
0 upgraded, 15 newly installed, 0 to remove and 1 not upgraded.
Need to get 31.0 MB of archives.
After this operation, 85.2 MB of additional disk space will be used.
Get:4 http://mirror.raiolanetworks.com/kali kali-last-snapshot/main amd64 fonts-unifont all 1:16.0.04-1.1 [2,381 kB]
Get:1 http://mirror.randhost.com/kali kali-last-snapshot/main amd64 fonts-ipafont-gothic all 00303-23 [3,515 kB]
Get:2 http://kali.download/kali kali-last-snapshot/main amd64 fonts-noto-color-emoji all 2.051-1 [9,992 kB]
Get:7 http://mirror.raiolanetworks.com/kali kali-last-snapshot/main amd64 libunwind8 amd64 1.8.1-0.4 [54.0 kB]
Get:10 http://mirror.raiolanetworks.com/kali kali-last-snapshot/main amd64 xfonts-encodings all 1:1.0.4-2.2 [577 kB]
Get:3 http://kali.download/kali kali-last-snapshot/main amd64 fonts-tlwg-loma-otf all 1:0.7.4-2 [139 kB]
Get:5 http://kali.download/kali kali-last-snapshot/main amd64 fonts-wqy-zenhei all 0.9.45-9 [7,473 kB]
Get:6 http://kali.download/kali kali-last-snapshot/main amd64 libfontenc1 amd64 1:1.1.10-1 [23.4 kB]
Get:8 http://kali.download/kali kali-last-snapshot/main amd64 libxfont2 amd64 1:2.0.10-1 [137 kB]
Get:9 http://http.kali.org/kali kali-last-snapshot/main amd64 x11-xkb-utils amd64 7.7+9 [159 kB]
Get:11 http://http.kali.org/kali kali-last-snapshot/main amd64 xfonts-utils amd64 1:7.7+7 [93.3 kB]
Get:12 http://http.kali.org/kali kali-last-snapshot/main amd64 xfonts-cyrillic all 1:1.0.5+nmu1 [385 kB]
Get:13 http://kali.download/kali kali-last-snapshot/main amd64 xfonts-scalable all 1:1.0.3-1.3 [306 kB]
Get:14 http://kali.download/kali kali-last-snapshot/main amd64 xserver-common all 2:21.1.26-1 [2,475 kB]
Get:15 http://kali.download/kali kali-last-snapshot/main amd64 xvfb amd64 2:21.1.26-1 [3,330 kB]
Fetched 31.0 MB in 37s (838 kB/s)
Selecting previously unselected package fonts-ipafont-gothic.
(Reading database… 267243 files and directories currently installed.)
Preparing to unpack …/00-fonts-ipafont-gothic_00303-23_all.deb…
Unpacking fonts-ipafont-gothic (00303-23)…
Selecting previously unselected package fonts-noto-color-emoji.
Preparing to unpack …/01-fonts-noto-color-emoji_2.051-1_all.deb…
Unpacking fonts-noto-color-emoji (2.051-1)…
Selecting previously unselected package fonts-tlwg-loma-otf.
Preparing to unpack …/02-fonts-tlwg-loma-otf_1%3a0.7.4-2_all.deb…
Unpacking fonts-tlwg-loma-otf (1:0.7.4-2)…
Selecting previously unselected package fonts-unifont.
Preparing to unpack …/03-fonts-unifont_1%3a16.0.04-1.1_all.deb…
Unpacking fonts-unifont (1:16.0.04-1.1)…
Selecting previously unselected package fonts-wqy-zenhei.
Preparing to unpack …/04-fonts-wqy-zenhei_0.9.45-9_all.deb…
Unpacking fonts-wqy-zenhei (0.9.45-9)…
Selecting previously unselected package libfontenc1:amd64.
Preparing to unpack …/05-libfontenc1_1%3a1.1.10-1_amd64.deb…
Unpacking libfontenc1:amd64 (1:1.1.10-1)…
Selecting previously unselected package libunwind8:amd64.
Preparing to unpack …/06-libunwind8_1.8.1-0.4_amd64.deb…
Unpacking libunwind8:amd64 (1.8.1-0.4)…
Selecting previously unselected package libxfont2:amd64.
Preparing to unpack …/07-libxfont2_1%3a2.0.10-1_amd64.deb…
Unpacking libxfont2:amd64 (1:2.0.10-1)…
Selecting previously unselected package x11-xkb-utils.
Preparing to unpack …/08-x11-xkb-utils_7.7+9_amd64.deb…
Unpacking x11-xkb-utils (7.7+9)…
Selecting previously unselected package xfonts-encodings.
Preparing to unpack …/09-xfonts-encodings_1%3a1.0.4-2.2_all.deb…
Unpacking xfonts-encodings (1:1.0.4-2.2)…
Selecting previously unselected package xfonts-utils.
Preparing to unpack …/10-xfonts-utils_1%3a7.7+7_amd64.deb…
Unpacking xfonts-utils (1:7.7+7)…
Selecting previously unselected package xfonts-cyrillic.
Preparing to unpack …/11-xfonts-cyrillic_1%3a1.0.5+nmu1_all.deb…
Unpacking xfonts-cyrillic (1:1.0.5+nmu1)…
Selecting previously unselected package xfonts-scalable.
Preparing to unpack …/12-xfonts-scalable_1%3a1.0.3-1.3_all.deb…
Unpacking xfonts-scalable (1:1.0.3-1.3)…
Selecting previously unselected package xserver-common.
Preparing to unpack …/13-xserver-common_2%3a21.1.26-1_all.deb…
Unpacking xserver-common (2:21.1.26-1)…
Selecting previously unselected package xvfb.
Preparing to unpack …/14-xvfb_2%3a21.1.26-1_amd64.deb…
Unpacking xvfb (2:21.1.26-1)…
Setting up fonts-noto-color-emoji (2.051-1)…
Setting up x11-xkb-utils (7.7+9)…
Setting up fonts-wqy-zenhei (0.9.45-9)…
Setting up libunwind8:amd64 (1.8.1-0.4)…
Setting up libfontenc1:amd64 (1:1.1.10-1)…
Setting up fonts-tlwg-loma-otf (1:0.7.4-2)…
Setting up xfonts-encodings (1:1.0.4-2.2)…
Setting up fonts-ipafont-gothic (00303-23)…
update-alternatives: using /usr/share/fonts/opentype/ipafont-gothic/ipag.ttf to provide /usr/share/fonts/truetype/fonts-japanese-gothic.ttf (fonts-japanese-gothic.ttf) in auto mode
Setting up xserver-common (2:21.1.26-1)…
Setting up libxfont2:amd64 (1:2.0.10-1)…
Setting up fonts-unifont (1:16.0.04-1.1)…
Setting up xvfb (2:21.1.26-1)…
Setting up xfonts-utils (1:7.7+7)…
Setting up xfonts-cyrillic (1:1.0.5+nmu1)…
Setting up xfonts-scalable (1:1.0.3-1.3)…
Processing triggers for libc-bin (2.43-8)…
Processing triggers for fontconfig (2.17.1-5)…
BEWARE: your OS is not officially supported by Playwright; downloading fallback build for ubuntu24.04-x64.
Downloading Chrome for Testing 160.0.8195.19 (playwright chromium v1259) from https://cdn.playwright.dev/builds/cft/160.0.8195.19/linux64/chrome-linux64.zip
206.2 MiB [======              ] 29% 169.6sError: read ETIMEDOUT
    at TLSWrap.onStreamRead (node:internal/stream_base_commons:221:20) {
  errno: -110,
  code: 'ETIMEDOUT',
  syscall: 'read'
}
Downloading Chrome for Testing 160.0.8195.19 (playwright chromium v1259) from https://cdn.playwright.dev/builds/cft/160.0.8195.19/linux64/chrome-linux64.zip
Error: getaddrinfo EAI_AGAIN cdn.playwright.dev
    at GetAddrInfoReqWrap.onlookupall [as oncomplete] (node:internal/dns/promises:101:17) {
  errno: -3001,
  code: 'EAI_AGAIN',
  syscall: 'getaddrinfo',
  hostname: 'cdn.playwright.dev'
}
Downloading Chrome for Testing 160.0.8195.19 (playwright chromium v1259) from https://cdn.playwright.dev/builds/cft/160.0.8195.19/linux64/chrome-linux64.zip
206.2 MiB [====================] 100% 0.0s
Chrome for Testing 160.0.8195.19 (playwright chromium v1259) downloaded to /home/rednapster/.cache/ms-playwright/chromium-1259
BEWARE: your OS is not officially supported by Playwright; downloading fallback build for ubuntu24.04-x64.
Downloading FFmpeg (playwright ffmpeg v1013) from https://cdn.playwright.dev/dbazure/download/playwright/builds/ffmpeg/1013/ffmpeg-linux.zip
2.2 MiB [====================] 100% 0.0s
FFmpeg (playwright ffmpeg v1013) downloaded to /home/rednapster/.cache/ms-playwright/ffmpeg-1013
BEWARE: your OS is not officially supported by Playwright; downloading fallback build for ubuntu24.04-x64.
Downloading Chrome Headless Shell 160.0.8195.19 (playwright chromium-headless-shell v1259) from https://cdn.playwright.dev/builds/cft/160.0.8195.19/linux64/chrome-headless-shell-linux64.zip
131.1 MiB [====================] 100% 0.0s
Chrome Headless Shell 160.0.8195.19 (playwright chromium-headless-shell v1259) downloaded to /home/rednapster/.cache/ms-playwright/chromium_headless_shell-1259

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32]
└─$ ~/pwenv/bin/playwright install chromium
BEWARE: your OS is not officially supported by Playwright; downloading fallback build for ubuntu24.04-x64.
BEWARE: your OS is not officially supported by Playwright; downloading fallback build for ubuntu24.04-x64.
BEWARE: your OS is not officially supported by Playwright; downloading fallback build for ubuntu24.04-x64.

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32]
└─$ sudo ~/pwenv/bin/python -m playwright install-deps chromium
BEWARE: your OS is not officially supported by Playwright; installing dependencies for ubuntu24.04-x64 as a fallback.
Installing dependencies...
Hit:1 http://http.kali.org/kali kali-last-snapshot InRelease
Reading package lists... Done
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
libasound2t64 is already the newest version (1.2.16.1-2).
libatk-bridge2.0-0t64 is already the newest version (2.62.2-1).
libatk1.0-0t64 is already the newest version (2.62.2-1).
libatspi2.0-0t64 is already the newest version (2.62.2-1).
libcairo2 is already the newest version (1.18.4-3+b1).
libcups2t64 is already the newest version (2.4.20-3).
libdbus-1-3 is already the newest version (1.16.4-1).
libdrm2 is already the newest version (2.4.134-3).
libgbm1 is already the newest version (26.2.7-1).
libglib2.0-0t64 is already the newest version (2.90.1-2).
libnspr4 is already the newest version (2:4.41-1).
libnss3 is already the newest version (2:3.134-1).
libpango-1.0-0 is already the newest version (1.58.2-1).
libx11-6 is already the newest version (2:1.8.14-1).
libxcb1 is already the newest version (1.17.0-2+b2).
libxcomposite1 is already the newest version (1:0.4.6-1+b2).
libxdamage1 is already the newest version (1:1.1.7-1+b1).
libxext6 is already the newest version (2:1.3.4-1+b4).
libxfixes3 is already the newest version (1:6.0.0-2+b5).
libxkbcommon0 is already the newest version (1.13.1-1).
libxrandr2 is already the newest version (2:1.5.4-1+b4).
xvfb is already the newest version (2:21.1.26-1).
fonts-noto-color-emoji is already the newest version (2.051-1).
fonts-unifont is already the newest version (1:16.0.04-1.1).
libfontconfig1 is already the newest version (2.17.1-5).
libfreetype6 is already the newest version (2.15.0+dfsg-1).
xfonts-cyrillic is already the newest version (1:1.0.5+nmu1).
xfonts-scalable is already the newest version (1:1.0.3-1.3).
fonts-liberation is already the newest version (1:2.1.5-3).
fonts-ipafont-gothic is already the newest version (00303-23).
fonts-wqy-zenhei is already the newest version (0.9.45-9).
fonts-tlwg-loma-otf is already the newest version (1:0.7.4-2).
fonts-freefont-ttf is already the newest version (20211204+svn4273-6).
Solving dependencies... Done
The following packages were automatically installed and are no longer required:
  libperl5.40 libpython3.13-minimal libpython3.13-stdlib openssh-client-gssapi
  perl-modules-5.40 python3.13 python3.13-minimal
Use 'sudo apt autoremove' to remove them.
0 upgraded, 0 newly installed, 0 to remove and 1 not upgraded.

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32]
└─$ ~/pwenv/bin/python ~/fetch_site.py https://managesarl.com home.html && head -80 home.html
TITLE: Logiciel de facturation au Maroc et gestion de stock | ManageSARL
URL: https://managesarl.com/
<!DOCTYPE html><html lang="fr"><head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Logiciel de facturation au Maroc et gestion de stock | ManageSARL</title>
<meta name="description" content="Devis et factures conformes au Maroc avec montant en lettres, stock, caisse, maintenance et signature client. Essai gratuit 14 jours, paiement par virement.">
<link rel="canonical" href="https://managesarl.com/">
<meta property="og:title" content="Logiciel de facturation au Maroc et gestion de stock | ManageSARL"><meta property="og:description" content="Devis et factures conformes au Maroc avec montant en lettres, stock, caisse, maintenance et signature client. Essai gratuit 14 jours, paiement par virement."><meta property="og:type" content="website"><meta property="og:url" content="https://managesarl.com/"><meta property="og:image" content="https://managesarl.com/og.png"><meta property="og:image:width" content="1200"><meta property="og:image:height" content="630"><meta name="twitter:card" content="summary_large_image"><link rel="alternate" hreflang="fr" href="https://managesarl.com/"><link rel="alternate" hreflang="ar" href="https://managesarl.com/ar/"><link rel="alternate" hreflang="en" href="https://managesarl.com/en/"><link rel="alternate" hreflang="x-default" href="https://managesarl.com/"><script type="application/ld+json">{"@context": "https://schema.org", "@graph": [{"@type": "Organization", "@id": "https://managesarl.com/#org", "name": "ManageSARL", "legalName": "GNF INDUSTRY SARL", "url": "https://managesarl.com/", "logo": "https://managesarl.com/icon.png", "email": "contact@managesarl.com", "telephone": "+212663373171", "address": {"@type": "PostalAddress", "streetAddress": "Lot 5 Zone Industrielle de Targa", "addressLocality": "Errachidia", "addressCountry": "MA"}}, {"@type": "SoftwareApplication", "name": "ManageSARL", "applicationCategory": "BusinessApplication", "operatingSystem": "Web, Windows, macOS", "url": "https://managesarl.com/", "publisher": {"@id": "https://managesarl.com/#org"}, "offers": [{"@type": "Offer", "name": "Starter, annuel", "price": "490", "priceCurrency": "MAD"}, {"@type": "Offer", "name": "Pro, annuel", "price": "1490", "priceCurrency": "MAD"}, {"@type": "Offer", "name": "Business Pro, annuel", "price": "2490", "priceCurrency": "MAD"}]}, {"@type": "WebSite", "@id": "https://managesarl.com/#website", "name": "ManageSARL", "url": "https://managesarl.com/", "publisher": {"@id": "https://managesarl.com/#org"}}]}</script>
<link rel="icon" href="/favicon.ico?v=4" sizes="16x16 32x32 48x48">
<link rel="icon" type="image/svg+xml" href="/favicon.svg?v=4">
<link rel="icon" type="image/png" sizes="192x192" href="/icon-192.png?v=4">
<link rel="apple-touch-icon" sizes="180x180" href="/apple-touch-icon.png?v=4">
<link rel="preload" as="font" type="font/woff2" href="/fonts/plus-jakarta-sans-latin-800-normal.woff2" crossorigin="">
<script>try{if(localStorage.getItem("sarl_theme")==="dark")document.documentElement.classList.add("dark")}catch(e){}</script>
<link rel="stylesheet" href="/site.css?v=1797362356">
<link rel="stylesheet" href="/tw.css?v=1797362356">
</head>
<body class="bg-white text-ink antialiased">
<div id="prog" style="transform: scaleX(0);"></div>
<header id="topnav" class="sticky top-0 z-50 bg-white/80 backdrop-blur-xl">
  <div class="mx-auto flex max-w-7xl items-center justify-between gap-2 px-4 py-3 sm:gap-6 lg:px-10 lg:py-4 xl:gap-8">
    <a href="/" class="flex shrink-0 items-center text-ink" aria-label="ManageSARL, accueil"><svg role="img" aria-label="ManageSARL" viewBox="0 0 591 120" class="h-6 w-auto sm:h-7" fill="currentColor"><g transform="translate(-12.6 9.6) scale(4.2)"><rect x="3" y="3" width="8" height="8" rx="2"></rect><rect x="13" y="3" width="8" height="5" rx="2"></rect><rect x="13" y="10" width="8" height="11" rx="2"></rect><rect x="3" y="13" width="8" height="8" rx="2"></rect></g>
      <path d="M148.1 84V42.2Q148.1 40.7 148.6 33.6H148.4Q147.1 36.9 146.3 38.7L125.4 84H124.1L103.1 39Q102 36.8 101.1 33.4H100.9Q101.2 37.4 101.2 41.3V84H97.1V25.2H100.9L122.9 72.6Q123.1 73 123.3 73.7Q123.6 74.4 123.8 75.1Q124.3 76.1 124.7 77.4H125L125.4 76.1Q125.4 76 126.8 72.2L148.4 25.2H152V84ZM191.4 84V75.6H191.2Q189.2 79.9 185.4 82.5Q181.6 85 176.9 85Q170.9 85 167.4 81.7Q163.9 78.3 163.9 73.2Q163.9 62.2 178.5 59.9L191.4 58Q191.4 44.4 181.2 44.4Q174.3 44.4 167.7 50V45.4Q170.1 43.6 174.1 42.3Q178.1 41 181.6 41Q188.1 41 191.6 45Q195.2 49 195.2 56.7V84ZM179.8 63.1Q173.2 64 170.6 66.1Q167.9 68.2 167.9 73Q167.9 76.7 170.4 79.2Q172.9 81.6 177.3 81.6Q183.4 81.6 187.4 77.1Q191.4 72.6 191.4 65.5V61.4ZM236.4 84V59.6Q236.4 44.4 225.4 44.4Q219.4 44.4 215.5 48.9Q211.6 53.3 211.6 59.9V84H207.8V42H211.6V49.6H211.7Q216.3 41 226.1 41Q232.9 41 236.5 45.5Q240.1 50 240.1 58.4V84ZM277.9 84V75.6H277.7Q275.7 79.9 271.9 82.5Q268 85 263.3 85Q257.4 85 253.9 81.7Q250.4 78.3 250.4 73.2Q250.4 62.2 264.9 59.9L277.9 58Q277.9 44.4 267.7 44.4Q260.8 44.4 254.2 50V45.4Q256.5 43.6 260.5 42.3Q264.5 41 268.1 41Q274.5 41 278.1 45Q281.6 49 281.6 56.7V84ZM266.3 63.1Q259.7 64 257 66.1Q254.4 68.2 254.4 73Q254.4 76.7 256.8 79.2Q259.3 81.6 263.8 81.6Q269.8 81.6 273.8 77.1Q277.9 72.6 277.9 65.5V61.4ZM327.9 80.9Q327.9 92.7 322.7 98.2Q317.5 103.7 306.6 103.7Q300.5 103.7 294.1 100.5V96.6Q300.7 100.3 306.7 100.3Q324.1 100.3 324.1 81.9V76.5H323.9Q319 85 308.8 85Q301 85 296.1 79.4Q291.2 73.8 291.2 63.7Q291.2 53.7 296.5 47.3Q301.8 41 310.5 41Q319.7 41 323.9 48.6H324.1V42H327.9ZM324.1 58.1Q324.1 52.5 320.3 48.5Q316.6 44.4 310.6 44.4Q303.6 44.4 299.4 49.6Q295.2 54.8 295.2 63.4Q295.2 72 299 76.8Q302.9 81.6 309.3 81.6Q316 81.6 320.1 77.2Q324.1 72.8 324.1 66.4ZM342.2 63.2Q342.2 71.8 346.2 76.7Q350.2 81.6 357.2 81.6Q364.2 81.6 371 76.4V80.4Q364.4 85 356.4 85Q348.3 85 343.3 79.2Q338.3 73.4 338.3 62.8Q338.3 53.6 343.5 47.3Q348.7 41 357.1 41Q364.9 41 369.1 46.5Q373.3 52 373.3 61.5V63.2ZM369.4 59.7Q369.1 52.5 365.9 48.4Q362.6 44.4 356.9 44.4Q351 44.4 347.2 48.4Q343.3 52.3 342.4 59.7Z"></path>
      <path fill-rule="evenodd" d="M401.0,16.0H577.0Q591.0,16.0 591.0,30.0V90.0Q591.0,104.0 577.0,104.0H401.0Q387.0,104.0 387.0,90.0V30.0Q387.0,16.0 401.0,16.0Z M441.6 70Q441.6 74.6 439.2 78Q436.7 81.5 432.3 83.1Q427.8 84.8 421.6 84.8Q414.3 84.8 408.3 82.4V69.7Q411.2 71.8 414.7 73.1Q418.2 74.4 421.2 74.4Q423.5 74.4 424.8 73.6Q426 72.8 426 71.2Q426 70.1 425.4 69.2Q424.8 68.4 423.5 67.6Q422.2 66.9 418.8 65.6Q407.6 61.3 407.6 51.7Q407.6 45 412.7 41Q417.8 37 426.4 37Q428.8 37 430.8 37.2Q432.9 37.4 434.5 37.7Q436.2 38 439.2 38.8V50.5Q433.4 47.4 427.7 47.4Q425.4 47.4 424 48.2Q422.6 49.1 422.6 50.6Q422.6 52.1 423.7 53Q424.8 54 428.5 55.5Q435.7 58.4 438.7 61.8Q441.6 65.3 441.6 70ZM476.2 84 474.2 75.5H460.4L458.2 84H443.2L459.1 37.8H476.4L491.4 84ZM467.5 47.8H467.2Q467.1 48.6 466.7 50.4Q466.3 52.2 462.8 65.6H471.6L468.4 53Q467.7 50.3 467.5 47.8ZM520.8 84 517.3 74Q516.3 71.1 514.7 69.4Q513.1 67.8 511.2 67.8H510.7V84H496.8V37.8H515.3Q525 37.8 529.6 41Q534.2 44.1 534.2 50.5Q534.2 55.3 531.5 58.5Q528.8 61.7 523.5 63.1V63.3Q526.5 64.2 528.4 66.2Q530.4 68.2 531.9 72.2L536.4 84ZM519.4 52.5Q519.4 50.1 518 48.8Q516.6 47.4 513.6 47.4H510.7V58H513.2Q516 58 517.7 56.4Q519.4 54.8 519.4 52.5ZM541.8 84V37.8H555.7V73.1H571.6V84Z"></path></svg></a>
    <nav class="navpill hidden shrink-0 items-center gap-1 rounded-full bg-white p-1.5 shadow-[0_8px_30px_-12px_rgba(11,18,32,.25)] ring-1 ring-slate-200 min-[1180px]:flex"><a href="/fonctionnalites" class="whitespace-nowrap rounded-full px-4 py-2 text-sm font-semibold text-slate-700 transition xl:px-5 ">Fonctionnalités</a><a href="https://demo.managesarl.com/login/enter" class="whitespace-nowrap rounded-full px-4 py-2 text-sm font-semibold text-slate-700 transition xl:px-5 ">Démo</a><a href="/tarifs" class="whitespace-nowrap rounded-full px-4 py-2 text-sm font-semibold text-slate-700 transition xl:px-5 ">Tarifs</a><a href="/contact" class="whitespace-nowrap rounded-full px-4 py-2 text-sm font-semibold text-slate-700 transition xl:px-5 ">Contact</a></nav>
    <div class="flex shrink-0 items-center gap-2 xl:gap-3">
      <!--LS|/|fr--><div class="lsw lsw-nav max-sm:hidden" dir="ltr" role="group" aria-label="Language"><span class="lsw-g"><svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><circle cx="12" cy="12" r="9.5"></circle><path d="M2.5 12h19M12 2.5c2.7 2.7 4 6 4 9.5s-1.3 6.8-4 9.5c-2.7-2.7-4-6-4-9.5s1.3-6.8 4-9.5z"></path></svg></span><a href="/" hreflang="fr" lang="fr" data-lang="fr" aria-current="true" title="Français" class="lsw-i on">FR</a><a href="/ar/" hreflang="ar" lang="ar" data-lang="ar" title="العربية" class="lsw-i">العربية</a><a href="/en/" hreflang="en" lang="en" data-lang="en" title="English" class="lsw-i">EN</a></div><!--/LS-->
      <button type="button" class="themebtn rounded-full p-2.5 text-slate-600 ring-1 ring-slate-200 transition hover:bg-slate-100" aria-label="Changer de thème (mode nuit / jour)" title="Mode nuit / jour"><svg class="moon" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M20 14.5A8.5 8.5 0 019.5 4a8.5 8.5 0 1010.5 10.5z"></path></svg><svg class="sun" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><circle cx="12" cy="12" r="4"></circle><path d="M12 2v2M12 20v2M2 12h2M20 12h2M4.9 4.9l1.4 1.4M17.7 17.7l1.4 1.4M4.9 19.1l1.4-1.4M17.7 6.3l1.4-1.4"></path></svg></button>
      <a href="https://app.managesarl.com/login" class="nav-login hidden whitespace-nowrap rounded-full px-3 py-2 text-sm font-semibold text-slate-700 hover:bg-slate-100 sm:inline-block">Connexion</a>
      <a href="https://app.managesarl.com/inscription" class="btn btn-ink whitespace-nowrap px-3.5 py-2.5 text-sm sm:px-5"><span class="hidden sm:inline">Essai gratuit 14 jours</span><span class="sm:hidden">Essai gratuit</span></a>
      <button id="menubtn" class="rounded-full p-2.5 ring-1 ring-slate-200 min-[1180px]:hidden" aria-label="Menu" aria-expanded="false"><svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round"><path d="M4 7h16M4 12h16M4 17h16"></path></svg></button>
    </div>
  </div>
  <div class="flex justify-center border-t border-slate-100 py-1.5 sm:hidden"><!--LS|/|fr--><div class="lsw " dir="ltr" role="group" aria-label="Language"><span class="lsw-g"><svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><circle cx="12" cy="12" r="9.5"></circle><path d="M2.5 12h19M12 2.5c2.7 2.7 4 6 4 9.5s-1.3 6.8-4 9.5c-2.7-2.7-4-6-4-9.5s1.3-6.8 4-9.5z"></path></svg></span><a href="/" hreflang="fr" lang="fr" data-lang="fr" aria-current="true" title="Français" class="lsw-i on">FR</a><a href="/ar/" hreflang="ar" lang="ar" data-lang="ar" title="العربية" class="lsw-i">العربية</a><a href="/en/" hreflang="en" lang="en" data-lang="en" title="English" class="lsw-i">EN</a></div><!--/LS--></div>
  <div id="menupanel" class="hidden border-t border-slate-100 bg-white px-4 pb-4 pt-2 min-[1180px]:hidden"><a href="/fonctionnalites" class="block rounded-xl px-4 py-3 text-base font-semibold text-slate-700">Fonctionnalités</a><a href="https://demo.managesarl.com/login/enter" class="block rounded-xl px-4 py-3 text-base font-semibold text-slate-700">Démo</a><a href="/tarifs" class="block rounded-xl px-4 py-3 text-base font-semibold text-slate-700">Tarifs</a><a href="/contact" class="block rounded-xl px-4 py-3 text-base font-semibold text-slate-700">Contact</a><a href="https://app.managesarl.com/login" class="nav-login mt-1 block rounded-xl px-4 py-3 text-base font-semibold text-slate-700">Connexion</a></div>
</header>
<main>
<section class="relative overflow-hidden">
  <div class="grid-bg absolute inset-0"></div>
  <div class="blob -left-24 top-10 h-80 w-80 bg-brand-sky/40"></div><div class="blob right-0 top-40 h-96 w-96 bg-brand/25" style="animation-delay:-6s"></div>
  <div class="relative mx-auto grid max-w-6xl items-center gap-12 px-4 pb-20 pt-14 md:pt-20 lg:grid-cols-[1.05fr_1fr]">
    <div>
      <span data-a="up" class="inline-flex items-center gap-2 rounded-full bg-white px-3.5 py-1.5 text-xs font-bold text-brand-dark shadow-sm ring-1 ring-slate-200 in"><i class="pulse-dot size-2 rounded-full bg-emerald-500"></i>Conçu pour les PME marocaines</span>
      <h1 data-a="up" style="--d:.08s" class="mt-6 text-[2.1rem] font-extrabold leading-[1.1] tracking-tight sm:text-[2.6rem] md:text-5xl in">Arrêtez de gérer votre business entre <span class="bg-gradient-to-r from-brand to-brand-sky bg-clip-text text-transparent">WhatsApp, des carnets et trois fichiers Excel.</span></h1>
      <p data-a="up" style="--d:.16s" class="mt-6 max-w-xl text-lg text-slate-600 in">Centralisez vos clients, vos stocks, vos BL signés et vos factures conformes à la loi marocaine dans une seule interface claire.</p>
      <div data-a="up" style="--d:.24s" class="mt-8 flex flex-wrap gap-3 in">
        <a href="https://app.managesarl.com/inscription" class="btn btn-brand px-7 py-3.5 text-base">Essayer 14 jours gratuitement</a>
        <a href="https://app.managesarl.com/choisir-offre" class="btn btn-line px-7 py-3.5 text-base" data-direct-cta="">S’abonner directement</a>
        <a href="https://demo.managesarl.com/login/enter" class="btn btn-line px-7 py-3.5 text-base">Voir la démo</a>
      </div>
      <p data-a="up" style="--d:.28s" class="mt-3 text-sm text-slate-500 in">Paiement par virement bancaire, activation sous 2 heures ouvrables. À partir de 490 DH TTC / an (TVA incluse), <a href="/tarifs" class="font-semibold underline underline-offset-4 hover:text-brand-dark">voir les tarifs</a>.</p>
      <ul data-a="up" style="--d:.32s" class="mt-7 flex flex-wrap gap-x-6 gap-y-2 text-sm font-semibold text-slate-600">
        <li class="flex items-center gap-1.5"><svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#059669" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12.5l4.5 4.5L19 7.5"></path></svg> Sans carte bancaire</li><li class="flex items-center gap-1.5"><svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#059669" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12.5l4.5 4.5L19 7.5"></path></svg> Sur téléphone et PC</li><li class="flex items-center gap-1.5"><svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#059669" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12.5l4.5 4.5L19 7.5"></path></svg> Paiement par virement</li></ul>
    </div>
    <div class="relative mx-auto w-full max-w-xl in" data-a="zoom" style="--d:.2s">
      <div id="stage" class="relative transition-transform duration-300 ease-out">
        <div class="frame">
          <div class="bar"><i></i><i></i><i></i><span>app.managesarl.com</span></div>
          <div class="grid grid-cols-[52px_1fr] bg-slate-50">
            <div class="flex flex-col items-center gap-3 border-r border-slate-200 bg-white py-4 text-slate-400"><svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="3" width="7" height="7" rx="1.5"></rect><rect x="14" y="3" width="7" height="7" rx="1.5"></rect><rect x="3" y="14" width="7" height="7" rx="1.5"></rect><rect x="14" y="14" width="7" height="7" rx="1.5"></rect></svg><svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 2.5l8.5 4.5v10L12 21.5 3.5 17V7z"></path><path d="M3.8 7.2L12 11.8l8.2-4.6M12 11.8v9.5"></path></svg><svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M6 2h9l5 5v15H6z"></path><path d="M14 2v6h6M9 13h7M9 17h7"></path></svg><svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M4 20V10M10 20V4M16 20v-8M22 20H2"></path></svg></div>
            <div class="p-4">
              <div class="grid grid-cols-3 gap-2.5">
                <div class="rounded-xl bg-white p-3 shadow-sm ring-1 ring-slate-200"><div class="text-[10px] font-semibold text-slate-500">CA du mois</div><div class="mt-1 text-lg font-extrabold"><span data-count="216665" data-sfx="">216 665</span><span class="text-[10px] font-bold text-slate-400"> MAD</span></div></div>
                <div class="rounded-xl bg-white p-3 shadow-sm ring-1 ring-slate-200"><div class="text-[10px] font-semibold text-slate-500">Encaissé</div><div class="mt-1 text-lg font-extrabold text-emerald-600"><span data-count="127716">127 716</span><span class="text-[10px] font-bold text-slate-400"> MAD</span></div></div>
                <div class="rounded-xl bg-white p-3 shadow-sm ring-1 ring-slate-200"><div class="text-[10px] font-semibold text-slate-500">Créances</div><div class="mt-1 text-lg font-extrabold text-amber-600"><span data-count="38949">38 949</span><span class="text-[10px] font-bold text-slate-400"> MAD</span></div></div>
              </div>
              <div class="mt-2.5 rounded-xl bg-white p-3 shadow-sm ring-1 ring-slate-200"><div class="text-[11px] font-bold">Chiffre d’affaires · 6 mois</div><div class="mt-2 flex h-24 items-end gap-2"><div class="bar-g w-full rounded-t-md bg-gradient-to-t from-brand to-brand-sky" style="height:34%;--d:0.5s"></div><div class="bar-g w-full rounded-t-md bg-gradient-to-t from-brand to-brand-sky" style="height:52%;--d:0.62s"></div><div class="bar-g w-full rounded-t-md bg-gradient-to-t from-brand to-brand-sky" style="height:40%;--d:0.74s"></div><div class="bar-g w-full rounded-t-md bg-gradient-to-t from-brand to-brand-sky" style="height:68%;--d:0.86s"></div><div class="bar-g w-full rounded-t-md bg-gradient-to-t from-brand to-brand-sky" style="height:58%;--d:0.98s"></div><div class="bar-g w-full rounded-t-md bg-gradient-to-t from-brand to-brand-sky" style="height:88%;--d:1.1s"></div></div></div>
              <div class="mt-2.5 space-y-1.5">
                <div class="rowin flex items-center justify-between rounded-lg bg-white px-3 py-2 text-[11px] shadow-sm ring-1 ring-slate-200" style="--d:1.1s"><b>FA-39/2026</b><span class="text-slate-500">Client comptoir</span><span class="rounded-full bg-emerald-100 px-2 py-0.5 font-bold text-emerald-700">Payé</span></div>
                <div class="rowin flex items-center justify-between rounded-lg bg-white px-3 py-2 text-[11px] shadow-sm ring-1 ring-slate-200" style="--d:1.3s"><b>DV-53/2026</b><span class="text-slate-500">Résidence Les Palmiers</span><span class="rounded-full bg-sky-100 px-2 py-0.5 font-bold text-sky-700">Devis</span></div>
              </div>
            </div>
          </div>
        </div>
        <div class="float1 absolute -right-3 -top-5 rounded-2xl bg-white px-4 py-3 text-xs shadow-2xl ring-1 ring-slate-200 sm:-right-8"><div class="flex items-center gap-2 font-bold"><span class="flex size-6 items-center justify-center rounded-full bg-emerald-500 text-white">✓</span>Facture payée</div><div class="mt-0.5 text-slate-500">Stock mis à jour</div></div>
        <div class="float2 absolute -bottom-6 -left-3 w-44 rounded-2xl bg-white p-3 shadow-2xl ring-1 ring-slate-200 sm:-left-10">
          <div class="text-[10px] font-bold text-slate-500">Signature du client</div>
          <svg viewBox="0 0 160 50" class="mt-1 h-11 w-full"><path class="sig" d="M6 36c10-26 18-26 20-8 2 14 8 14 14-2 5-13 12-12 12 0 0 10 8 8 14-4 5-10 12-6 10 4-2 8 6 8 14 0 8-9 16-6 24-2" fill="none" stroke="#0b1220" stroke-width="2.4" stroke-linecap="round"></path></svg>
          <div class="mt-1 rounded-lg bg-ink py-1.5 text-center text-[11px] font-bold text-white">Valider</div></div>
        <div class="float3 absolute -right-2 bottom-14 rounded-2xl bg-white px-4 py-3 text-xs shadow-2xl ring-1 ring-slate-200 sm:-right-10"><div class="flex items-center gap-2 font-bold text-rose-600"><span class="size-2 rounded-full bg-rose-500"></span>Stock bas</div><div class="mt-0.5 text-slate-500">Gaz R32 : 2 restants</div></div>
      </div>

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32]
└─$ ~/pwenv/bin/python ~/fetch_site.py https://app.managesarl.com app.html && head -80 app.html
TITLE: Connexion · ManageSARL
URL: https://app.managesarl.com/login
<!DOCTYPE html><html lang="fr" dir="ltr" class="S_0dea_variable T9aC-a_variable light"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover"><link rel="stylesheet" href="/_next/static/chunks/0put1125alx5m.css" nonce="" data-precedence="next"><link rel="stylesheet" href="/_next/static/chunks/2vpormuop2qnv.css" nonce="" data-precedence="next"><link rel="preload" as="script" fetchpriority="low" nonce="" href="/_next/static/chunks/310vm2bl3xxpt.js"><script src="/_next/static/chunks/0u52r497rfyar.js" async="" nonce=""></script><script src="/_next/static/chunks/135ch7k38v3rr.js" async="" nonce=""></script><script src="/_next/static/chunks/3fosoh-pxeu6t.js" async="" nonce=""></script><script src="/_next/static/chunks/turbopack-077hmtqrhcoji.js" async="" nonce=""></script><script src="/_next/static/chunks/100bmt-ehf97i.js" async="" nonce=""></script><script src="/_next/static/chunks/3864f98sdnqe8.js" async="" nonce=""></script><script src="/_next/static/chunks/15nr9_4-9gwqn.js" async="" nonce=""></script><meta name="theme-color" content="#f1f6fc" media="(prefers-color-scheme: light)"><meta name="theme-color" content="#080b11" media="(prefers-color-scheme: dark)"><title>Connexion · ManageSARL</title><meta name="description" content="Gestion de stock, ventes et achats"><link rel="manifest" href="/manifest.webmanifest"><meta name="mobile-web-app-capable" content="yes"><meta name="apple-mobile-web-app-title" content="ManageSARL"><meta name="apple-mobile-web-app-status-bar-style" content="default"><link rel="icon" href="/favicon.ico?v=4" sizes="16x16 32x32 48x48" type="image/x-icon"><link rel="icon" href="/favicon.svg?v=4" type="image/svg+xml"><link rel="icon" href="/icon.png?v=4" sizes="256x256" type="image/png"><link rel="apple-touch-icon" href="/apple-touch-icon.png?v=4" sizes="180x180" type="image/png"><meta name="next-size-adjust" content=""><script nonce="">try{var t=localStorage.getItem('theme');if(t!=='dark'&&t!=='light')t=matchMedia('(prefers-color-scheme: dark)').matches?'dark':'light';document.documentElement.classList.add(t)}catch(e){}</script><script src="/_next/static/chunks/0cz1d0mv5g_q7.js" nomodule="" nonce=""></script><link rel="preload" href="/_next/static/media/53897e768d329f66-s.p.3t6q91iet4nsy.woff2" as="font" crossorigin="" nonce="" type="font/woff2"><link rel="preload" href="/_next/static/media/d8aeca813a9ab546-s.p.18rizl4rsrl42.woff2" as="font" crossorigin="" nonce="" type="font/woff2"></head><body><div hidden=""><!--$--><!--/$--></div><div dir="ltr" role="group" aria-label="Language / اللغة" data-lang-switch="true" class="no-print inline-flex items-center gap-0.5 rounded-full bg-card/90 p-[3px] text-xs font-bold whitespace-nowrap shadow-sm ring-1 ring-line backdrop-blur fixed top-2 right-2 z-[60] "><span class="flex pr-0.5 pl-1.5 text-volt "><svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><circle cx="12" cy="12" r="9.5"></circle><path d="M2.5 12h19M12 2.5c2.7 2.7 4 6 4 9.5s-1.3 6.8-4 9.5c-2.7-2.7-4-6-4-9.5s1.3-6.8 4-9.5z"></path></svg></span><button type="button" lang="fr" title="Français" aria-pressed="true" data-lang="fr" class="rounded-full px-2.5 py-1.5 leading-none transition bg-fg text-bg">FR</button><button type="button" lang="ar" title="العربية" aria-pressed="false" data-lang="ar" class="rounded-full px-2.5 py-1.5 leading-none transition text-muted hover:text-fg">العربية</button><button type="button" lang="en" title="English" aria-pressed="false" data-lang="en" class="rounded-full px-2.5 py-1.5 leading-none transition text-muted hover:text-fg">EN</button></div><div class="bg-blobs" aria-hidden="true"><i></i><i></i><i></i></div><main class="flex min-h-dvh items-center justify-center px-4"><div class="w-full max-w-sm"><div class="mb-6 flex flex-col items-center gap-2 text-fg"><svg role="img" aria-label="ManageSARL" viewBox="0 0 591 120" class="w-auto h-12" fill="currentColor"><g transform="translate(-12.6 9.6) scale(4.2)"><rect x="3" y="3" width="8" height="8" rx="2"></rect><rect x="13" y="3" width="8" height="5" rx="2"></rect><rect x="13" y="10" width="8" height="11" rx="2"></rect><rect x="3" y="13" width="8" height="8" rx="2"></rect></g><path d="M148.1 84V42.2Q148.1 40.7 148.6 33.6H148.4Q147.1 36.9 146.3 38.7L125.4 84H124.1L103.1 39Q102 36.8 101.1 33.4H100.9Q101.2 37.4 101.2 41.3V84H97.1V25.2H100.9L122.9 72.6Q123.1 73 123.3 73.7Q123.6 74.4 123.8 75.1Q124.3 76.1 124.7 77.4H125L125.4 76.1Q125.4 76 126.8 72.2L148.4 25.2H152V84ZM191.4 84V75.6H191.2Q189.2 79.9 185.4 82.5Q181.6 85 176.9 85Q170.9 85 167.4 81.7Q163.9 78.3 163.9 73.2Q163.9 62.2 178.5 59.9L191.4 58Q191.4 44.4 181.2 44.4Q174.3 44.4 167.7 50V45.4Q170.1 43.6 174.1 42.3Q178.1 41 181.6 41Q188.1 41 191.6 45Q195.2 49 195.2 56.7V84ZM179.8 63.1Q173.2 64 170.6 66.1Q167.9 68.2 167.9 73Q167.9 76.7 170.4 79.2Q172.9 81.6 177.3 81.6Q183.4 81.6 187.4 77.1Q191.4 72.6 191.4 65.5V61.4ZM236.4 84V59.6Q236.4 44.4 225.4 44.4Q219.4 44.4 215.5 48.9Q211.6 53.3 211.6 59.9V84H207.8V42H211.6V49.6H211.7Q216.3 41 226.1 41Q232.9 41 236.5 45.5Q240.1 50 240.1 58.4V84ZM277.9 84V75.6H277.7Q275.7 79.9 271.9 82.5Q268 85 263.3 85Q257.4 85 253.9 81.7Q250.4 78.3 250.4 73.2Q250.4 62.2 264.9 59.9L277.9 58Q277.9 44.4 267.7 44.4Q260.8 44.4 254.2 50V45.4Q256.5 43.6 260.5 42.3Q264.5 41 268.1 41Q274.5 41 278.1 45Q281.6 49 281.6 56.7V84ZM266.3 63.1Q259.7 64 257 66.1Q254.4 68.2 254.4 73Q254.4 76.7 256.8 79.2Q259.3 81.6 263.8 81.6Q269.8 81.6 273.8 77.1Q277.9 72.6 277.9 65.5V61.4ZM327.9 80.9Q327.9 92.7 322.7 98.2Q317.5 103.7 306.6 103.7Q300.5 103.7 294.1 100.5V96.6Q300.7 100.3 306.7 100.3Q324.1 100.3 324.1 81.9V76.5H323.9Q319 85 308.8 85Q301 85 296.1 79.4Q291.2 73.8 291.2 63.7Q291.2 53.7 296.5 47.3Q301.8 41 310.5 41Q319.7 41 323.9 48.6H324.1V42H327.9ZM324.1 58.1Q324.1 52.5 320.3 48.5Q316.6 44.4 310.6 44.4Q303.6 44.4 299.4 49.6Q295.2 54.8 295.2 63.4Q295.2 72 299 76.8Q302.9 81.6 309.3 81.6Q316 81.6 320.1 77.2Q324.1 72.8 324.1 66.4ZM342.2 63.2Q342.2 71.8 346.2 76.7Q350.2 81.6 357.2 81.6Q364.2 81.6 371 76.4V80.4Q364.4 85 356.4 85Q348.3 85 343.3 79.2Q338.3 73.4 338.3 62.8Q338.3 53.6 343.5 47.3Q348.7 41 357.1 41Q364.9 41 369.1 46.5Q373.3 52 373.3 61.5V63.2ZM369.4 59.7Q369.1 52.5 365.9 48.4Q362.6 44.4 356.9 44.4Q351 44.4 347.2 48.4Q343.3 52.3 342.4 59.7Z"></path><path fill-rule="evenodd" d="M401.0,16.0H577.0Q591.0,16.0 591.0,30.0V90.0Q591.0,104.0 577.0,104.0H401.0Q387.0,104.0 387.0,90.0V30.0Q387.0,16.0 401.0,16.0Z M441.6 70Q441.6 74.6 439.2 78Q436.7 81.5 432.3 83.1Q427.8 84.8 421.6 84.8Q414.3 84.8 408.3 82.4V69.7Q411.2 71.8 414.7 73.1Q418.2 74.4 421.2 74.4Q423.5 74.4 424.8 73.6Q426 72.8 426 71.2Q426 70.1 425.4 69.2Q424.8 68.4 423.5 67.6Q422.2 66.9 418.8 65.6Q407.6 61.3 407.6 51.7Q407.6 45 412.7 41Q417.8 37 426.4 37Q428.8 37 430.8 37.2Q432.9 37.4 434.5 37.7Q436.2 38 439.2 38.8V50.5Q433.4 47.4 427.7 47.4Q425.4 47.4 424 48.2Q422.6 49.1 422.6 50.6Q422.6 52.1 423.7 53Q424.8 54 428.5 55.5Q435.7 58.4 438.7 61.8Q441.6 65.3 441.6 70ZM476.2 84 474.2 75.5H460.4L458.2 84H443.2L459.1 37.8H476.4L491.4 84ZM467.5 47.8H467.2Q467.1 48.6 466.7 50.4Q466.3 52.2 462.8 65.6H471.6L468.4 53Q467.7 50.3 467.5 47.8ZM520.8 84 517.3 74Q516.3 71.1 514.7 69.4Q513.1 67.8 511.2 67.8H510.7V84H496.8V37.8H515.3Q525 37.8 529.6 41Q534.2 44.1 534.2 50.5Q534.2 55.3 531.5 58.5Q528.8 61.7 523.5 63.1V63.3Q526.5 64.2 528.4 66.2Q530.4 68.2 531.9 72.2L536.4 84ZM519.4 52.5Q519.4 50.1 518 48.8Q516.6 47.4 513.6 47.4H510.7V58H513.2Q516 58 517.7 56.4Q519.4 54.8 519.4 52.5ZM541.8 84V37.8H555.7V73.1H571.6V84Z"></path></svg></div><form class="card space-y-4 p-5" action="" enctype="multipart/form-data" method="POST"><input type="hidden" name="$ACTION_ID_4002c33ee19b4044cf2ab0667a086f51db64a03feb"><label class="block"><span class="label">Code entreprise</span><input class="input" autocapitalize="none" autocorrect="off" placeholder="Code de votre entreprise (obligatoire)" required="" aria-required="true" aria-describedby="code-help" name="code" value=""><span id="code-help" dir="ltr" class="mt-1.5 block text-xs text-muted" data-code-help="true">Votre code entreprise vous a été envoyé par e-mail lors de votre inscription.</span></label><details class="-mt-2 text-sm" data-forgot="true"><summary class="cursor-pointer py-1 text-xs font-semibold text-volt select-none" dir="ltr">Code oublié ? Renvoyer par e-mail</summary><div class="mt-2 flex gap-2"><input form="resendform" type="email" required="" class="input min-w-0 flex-1" placeholder="Votre adresse e-mail" aria-label="Adresse e-mail" autocomplete="email" dir="ltr" name="email"><button form="resendform" class="btn-ghost shrink-0">Renvoyer mon code</button></div></details><label class="block"><span class="label">Identifiant</span><input class="input" autocomplete="username" autocapitalize="none" required="" name="username"></label><label class="block"><span class="label">Mot de passe</span><span class="relative block"><input autocomplete="current-password" required="" type="password" autocapitalize="none" spellcheck="false" class="input !pe-11" name="password"><button type="button" class="absolute inset-y-0 end-0 flex w-11 items-center justify-center rounded-xl text-muted hover:text-fg" aria-label="Afficher le mot de passe" aria-pressed="false" data-eye="true"><svg xmlns="http://www.w3.org/2000/svg" width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-eye" aria-hidden="true"><path d="M2.062 12.348a1 1 0 0 1 0-.696 10.75 10.75 0 0 1 19.876 0 1 1 0 0 1 0 .696 10.75 10.75 0 0 1-19.876 0"></path><circle cx="12" cy="12" r="3"></circle></svg></button></span></label><button type="submit" class="btn-primary w-full" aria-busy="false">Se connecter</button><a class="block py-0.5 text-center text-sm text-muted hover:text-fg" href="/inscription">Pas encore de compte ? Essai gratuit 14 jours</a></form><form id="resendform" action="" enctype="multipart/form-data" method="POST"><input type="hidden" name="$ACTION_ID_402b51fcf2a61dadca3acc11346cf41b06d14101b6"></form><a href="https://managesarl.com/confidentialite" target="_blank" rel="noreferrer" class="mt-4 block py-1 text-center text-sm text-muted underline hover:text-fg" data-privacy-link="true">Politique de Confidentialité</a></div></main><!--$--><!--/$--><script nonce="" id="_R_">(globalThis["TURBOPACK"] || (globalThis["TURBOPACK"] = [])).push({"otherChunks":["static/chunks/310vm2bl3xxpt.js","static/chunks/0u52r497rfyar.js","static/chunks/135ch7k38v3rr.js","static/chunks/3fosoh-pxeu6t.js"],"runtimeModuleIds":[94553]});</script><script src="/_next/static/chunks/310vm2bl3xxpt.js" nonce="" async=""></script><script nonce="">(self.__next_f=self.__next_f||[]).push([0])</script><script nonce="">self.__next_f.push([1,"1:\"$Sreact.fragment\"\n4:\"/_next/static/chunks/100bmt-ehf97i.js\"\n5:I[39756,[\"$4\"],\"default\"]\n6:I[37457,[\"$4\"],\"default\"]\na:I[97367,[\"$4\"],\"OutletBoundary\"]\nb:\"$Sreact.suspense\"\nd:\"ViewportBoundary\"\ne:I[97367,[\"$4\"],\"$d\"]\n10:\"MetadataBoundary\"\n11:I[97367,[\"$4\"],\"$10\"]\n13:I[68027,[\"$4\"],\"default\",1]\n:HL[\"/_next/static/chunks/0put1125alx5m.css\",\"style\",{\"nonce\":\"ZGJiMDg3NDUtMDY1Yi00YzI2LThkOTktZWEyNzZlMzc5MTIz\"}]\n:HL[\"/_next/static/chunks/2vpormuop2qnv.css\",\"style\",{\"nonce\":\"ZGJiMDg3NDUtMDY1Yi00YzI2LThkOTktZWEyNzZlMzc5MTIz\"}]\n:HL[\"/_next/static/media/53897e768d329f66-s.p.3t6q91iet4nsy.woff2\",\"font\",{\"crossOrigin\":\"\",\"nonce\":\"ZGJiMDg3NDUtMDY1Yi00YzI2LThkOTktZWEyNzZlMzc5MTIz\",\"type\":\"font/woff2\"}]\n:HL[\"/_next/static/media/d8aeca813a9ab546-s.p.18rizl4rsrl42.woff2\",\"font\",{\"crossOrigin\":\"\",\"nonce\":\"ZGJiMDg3NDUtMDY1Yi00YzI2LThkOTktZWEyNzZlMzc5MTIz\",\"type\":\"font/woff2\"}]\n7:X\n8:[[\"children\",{\"s\":\"__PAGE__\",\"d\":{\"r\":[\"$\",\"$1\",\"c\",{\"children\":[\"$L9\",[[\"$\",\"script\",\"script-0\",{\"src\":\"/_next/static/chunks/15nr9_4-9gwqn.js\",\"async\":true,\"nonce\":\"ZGJiMDg3NDUtMDY1Yi00YzI2LThkOTktZWEyNzZlMzc5MTIz\"}]],[\"$\",\"$La\",null,{\"children\":[\"$\",\"$b\",null,{\"name\":\"Next.MetadataOutlet\",\"children\":\"$@c\"}]}]]}],\"p\":false,\"v\":null}}]]\n3:[[\"children\",{\"s\":\"login\",\"d\":{\"r\":[\"$\",\"$1\",\"c\",{\"children\":[null,[\"$\",\"$L5\",null,{\"parallelRouterKey\":\"children\",\"error\":\"$undefined\",\"errorStyles\":\"$undefined\",\"errorScripts\":\"$undefined\",\"template\":[\"$\",\"$L6\",null,{}],\"templateStyles\":\"$undefined\",\"templateScripts\":\"$undefined\",\"notFound\":\"$undefined\",\"forbidden\":\"$undefined\",\"unauthorized\":\"$undefined\"}]]}],\"p\":false,\"v\":\"$7\"},\"c\":\"$Q8\"}]]\n0:{\"P\":null,\"c\":[\"\",\"login\"],\"q\":\"\",\"i\":false,\"t\":{\"t\":{\"s\":\"\",\"h\":16,\"d\":{\"r\":[\"$\",\"$1\",\"c\",{\"children\":[[[\"$\",\"link\",\"0\",{\"rel\":\"stylesheet\",\"href\":\"/_next/static/chunks/0put1125alx5m.css\",\"precedence\":\"next\",\"crossOrigin\":\"$undefined\",\"nonce\":\"ZGJiMDg3NDUtMDY1Yi00YzI2LThkOTktZWEyNzZlMzc5MTIz\"}],[\"$\",\"link\",\"1\",{\"rel\":\"stylesheet\",\"href\":\"/_next/static/chunks/2vpormuop2qnv.css\",\"precedence\":\"next\",\"crossOrigin\":\"$undefined\",\"nonce\":\"ZGJiMDg3NDUtMDY1Yi00YzI2LThkOTktZWEyNzZlMzc5MTIz\"}],[\"$\",\"script\",\"script-0\",{\"src\":\"/_next/static/chunks/100bmt-ehf97i.js\",\"async\":true,\"nonce\":\"ZGJiMDg3NDUtMDY1Yi00YzI2LThkOTktZWEyNzZlMzc5MTIz\"}]],\"$L2\"]}],\"p\":false,\"v\":null},\"c\":\"$Q3\"},\"h\":{\"r\":[\"$\",\"$1\",\"h\",{\"children\":[null,[\"$\",\"$Le\",null,{\"children\":\"$Lf\"}],[\"$\",\"$L11\",null,{\"children\":[[\"$\",\"div\",null,{\"hidden\":true,\"children\":[\"$\",\"$b\",null,{\"name\":\"Next.Metadata\",\"children\":\"$L12\"}]}],null]}],[\"$\",\"meta\",null,{\"name\":\"next-size-adjust\",\"content\":\"\"}]]}],\"p\":false,\"v\":null}},\"m\":\"$undefined\",\"G\":[\"$13\",[[\"$\",\"link\",\"0\",{\"rel\":\"stylesheet\",\"href\":\"/_next/static/chunks/0put1125alx5m.css\",\"precedence\":\"next\",\"crossOrigin\":\"$undefined\",\"nonce\":\"ZGJiMDg3NDUtMDY1Yi00YzI2LThkOTktZWEyNzZlMzc5MTIz\"}],[\"$\",\"link\",\"1\",{\"rel\":\"stylesheet\",\"href\":\"/_next/static/chunks/2vpormuop2qnv.css\",\"precedence\":\"next\",\"crossOrigin\":\"$undefined\",\"nonce\":\"ZGJiMDg3NDUtMDY1Yi00YzI2LThkOTktZWEyNzZlMzc5MTIz\"}]]],\"S\":false,\"r\":\"$undefined\",\"s\":\"$undefined\",\"a\":\"$undefined\",\"l\":\"$undefined\",\"p\":\"$undefined\",\"d\":\"$undefined\",\"b\":\"Gru1wy5hpqF49bytbj4mR\"}\n14:I[66183,[\"$4\"],\"default\"]\n15:I[75442,[\"$4\"],\"default\"]\n16:I[22263,[\"$4\"],\"default\"]\n17:\"/_next/static/chunks/3864f98sdnqe8.js\"\n18:I[52018,[\"$4\",\"$17\"],\"default\"]\n7:C\n2:[\"$\",\"html\",null,{\"lang\":\"fr\",\"dir\":\"ltr\",\"className\":\"S_0dea_variable T9aC-a_variable\",\"style\":\"$undefined\",\"suppressHydrationWarning\":true,\"children\":[[\"$\",\"head\",null,{\"children\":[false,[\"$\",\"script\",null,{\"nonce\":\"ZGJiMDg3NDUtMDY1Yi00YzI2LThkOTktZWEyNzZlMzc5MTIz\",\"suppressHydrationWarning\":true,\"dangerouslySetInnerHTML\":{\"__html\":\"try{var t=localStorage.getItem('theme');if(t!=='dark'\u0026\u0026t!=='light')t=matchMedia('(prefers-color-scheme: dark)').matches?'dark':'light';document.documentElement.classList.add(t)}catch(e){}\"}}]]}],[\"$\",\"body\",null,{\"children\":[[\"$\",\"$L14\",null,{}],[\"$\",\"$L15\",null,{\"lang\":\"fr\"}],[\"$\",\"$L16\",null,{\"lang\":\"fr\"}],[\"$\",\"div\",null,{\"className\":\"bg-blobs\",\"aria-hidden\":\"true\",\"children\":[[\"$\",\"i\",null,{}],[\"$\",\"i\",null,{}],[\"$\",\"i\",null,{}]]}],[\"$\",\"$L5\",null,{\"parallelRouterKey\":\"children\",\"error\":\"$18\",\"errorStyles\":[],\"errorScripts\":[[\"$\",\"script\",\"script-0\",{\"src\":\"/_next/static/chunks/3864f98sdnqe8.js\",\"async\":true,\"nonce\":\"ZGJiMDg3NDUtMDY1Yi00YzI2LThkOTktZWEyNzZlMzc5MTIz\"}]],\"template\":[\"$\",\"$L6\",null,{}],\"templateStyles\":\"$undefined\",\"templateScripts\":\"$undefined\",\"notFound\":[[[\"$\",\"title\",null,{\"children\":\"404: This page could not be found.\"}],[\"$\",\"div\",null,{\"style\":{\"fontFamily\":\"system-ui,\\\"Segoe UI\\\",Roboto,Helvetica,Arial,sans-serif,\\\"Apple Color Emoji\\\",\\\"Segoe UI Emoji\\\"\",\"height\":\"100vh\",\"textAlign\":\"center\",\"display\":\"flex\",\"flexDirection\":\"column\",\"alignItems\":\"center\",\"justifyContent\":\"center\"},\"children\":[\"$\",\"div\",null,{\"children\":[[\"$\",\"style\",null,{\"dangerouslySetInnerHTML\":{\"__html\":\"body{color:#000;background:#fff;margin:0}.next-error-h1{border-right:1px solid rgba(0,0,0,.3)}@media (prefers-color-scheme:dark){body{color:#fff;background:#000}.next-error-h1{border-right:1px solid rgba(255,255,255,.3)}}\"}}],[\"$\",\"h1\",null,{\"className\":\"next-error-h1\",\"style\":{\"display\":\"inline-block\",\"margin\":\"0 20px 0 0\",\"padding\":\"0 23px 0 0\",\"fontSize\":24,\"fontWeight\":500,\"verticalAlign\":\"top\",\"lineHeight\":\"49px\"},\"children\":404}],[\"$\",\"div\",null,{\"style\":{\"display\":\"inline-block\"},\"children\":[\"$\",\"h2\",null,{\"style\":{\"fontSize\":14,\"fontWeight\":400,\"lineHeight\":\"49px\",\"margin\":0},\"children\":\"This page could not be found.\"}]}]]}]}]],[]],\"forbidden\":\"$undefined\",\"unauthorized\":\"$undefined\"}]]}]]}]\n19:T7ff,M148.1 84V42.2Q148.1 40.7 148.6 33.6H148.4Q147.1 36.9 146.3 38.7L125.4 84H124.1L103.1 39Q102 36.8 101.1 33.4H100.9Q101.2 37.4 101.2 41.3V84H97.1V25.2H100.9L122.9 72.6Q123.1 73 123.3 73.7Q123.6 74.4 123.8 75.1Q124.3 76.1 124.7 77.4H125L125.4 76.1Q125.4 76 126.8 72.2L148.4 25.2H152V84ZM191.4 84V75.6H191.2Q189.2 79.9 185.4 82.5Q181.6 85 176.9 85Q170.9 85 167.4 81.7Q163.9 78.3 163.9 73.2Q163.9 62.2 178.5 59.9L191.4 58Q191.4 44.4 181.2 44.4Q174.3 44.4 167.7 50V45.4Q170.1 43.6 174.1 42.3Q178.1 41 181.6 41Q188.1 41 191.6 45Q195.2 49 195.2 56.7V84ZM179.8 63.1Q173.2 64 170.6 66.1Q167.9 68.2 167.9 73Q167.9 76.7 170.4 79.2Q172.9 81.6 177.3 81.6Q183.4 81.6 187.4 77.1Q191.4 72.6 191.4 65.5V61.4ZM236.4 84V59.6Q236.4 44.4 225.4 44.4Q219.4 44.4 215.5 48.9Q211.6 53.3 211.6 59.9V84H207.8V42H211.6V49.6H211.7Q216.3 41 226.1 41Q232.9 41 236.5 45.5Q240.1 50 240.1 58.4V84ZM277.9 84V75.6H277.7Q275.7 79.9 271.9 82.5Q268 85 263.3 85Q257.4 85 253.9 81.7Q250.4 78.3 250.4 73.2Q250.4 62.2 264.9 59.9L277.9 58Q277.9 44.4 267.7 44.4Q260.8 44.4 254.2 50V45.4Q256.5 43.6 260.5 42.3Q264.5 41 268.1 41Q274.5 41 278.1 45Q281.6 49 281.6 56.7V84ZM266.3 63.1Q259.7 64 257 66.1Q254.4 68.2 254.4 73Q254.4 76.7 256.8 79.2Q259.3 81.6 263.8 81.6Q269.8 81.6 273.8 77.1Q277.9 72.6 277.9 65.5V61.4ZM327.9 80.9Q327.9 92.7 322.7 98.2Q317.5 103.7 306.6 103.7Q300.5 103.7 294.1 100.5V96.6Q300.7 100.3 306.7 100.3Q324.1 100.3 324.1 81.9V76.5H323.9Q319 85 308.8 85Q301 85 296.1 79.4Q291.2 73.8 291.2 63.7Q291.2 53.7 296.5 47.3Q301.8 41 310.5 41Q319.7 41 323.9 48.6H324.1V42H327.9ZM324.1 58.1Q324.1 52.5 320.3 48.5Q316.6 44.4 310.6 44.4Q303.6 44.4 299.4 49.6Q295.2 54.8 295.2 63.4Q295.2 72 299 76.8Q302.9 81.6 309.3 81.6Q316 81.6 320.1 77.2Q324.1 72.8 324.1 66.4ZM342.2 63.2Q342.2 71.8 346.2 76.7Q350.2 81.6 357.2 81.6Q364.2 81.6 371 76.4V80.4Q364.4 85 356.4 85Q348.3 85 343.3 79.2Q338.3 73.4 338.3 62.8Q338.3 53.6 343.5 47.3Q348.7 41 357.1 41Q364.9 41 369.1 46.5Q373.3 52 373.3 61.5V63.2ZM369.4 59.7Q369.1 52.5 365.9 48.4Q362.6 44.4 356.9 44.4Q351 44.4 347.2 48.4Q343.3 52.3 342.4 59.7Z1a:T4a4,M401.0,16.0H577.0Q591.0,16.0 591.0,30.0V90.0Q591.0,104.0 577.0,104.0H401.0Q387.0,104.0 387.0,90.0V30.0Q387.0,16.0 401.0,16.0Z M441.6 70Q441.6 74.6 439.2 78Q436.7 81.5 432.3 83.1Q427.8 84.8 421.6 84.8Q414.3 84.8 408.3 82.4V69.7Q411.2 71.8 414.7 73.1Q418.2 74.4 421.2 74.4Q423.5 74.4 424.8 73.6Q426 72.8 426 71.2Q426 70.1 425.4 69.2Q424.8 68.4 423.5 67.6Q422.2 66.9 418.8 65.6Q407.6 61.3 407.6 51.7Q407.6 45 412.7 41Q417.8 37 426.4 37Q428.8 37 430.8 37.2Q432.9 37.4 434.5 37.7Q436.2 38 439.2 38.8V50.5Q433.4 47.4 427.7 47.4Q425.4 47.4 424 48.2Q422.6 49.1 422.6 50.6Q422.6 52.1 423.7 53Q424.8 54 428.5 55.5Q435.7 58.4 438.7 61.8Q441.6 65.3 441.6 70ZM476.2 84 474.2 75.5H460.4L458.2 84H443.2L459.1 37.8H476.4L491.4 84ZM467.5 47.8H467.2Q467.1 48.6 466.7 50.4Q466.3 52.2 462.8 65.6H471.6L468.4 53Q467.7 50.3 467.5 47.8ZM520.8 84 517.3 74Q516.3 71.1 514.7 69.4Q513.1 67.8 511.2 67.8H510.7V84H496.8V37.8H515.3Q525 37.8 529.6 41Q534.2 44.1 534.2 50.5Q534.2 55.3 531.5 58.5Q528.8 61.7 523.5 63.1V63.3Q526.5 64.2 528.4 66.2Q530.4 68.2 531.9 72.2L536.4 84ZM519.4 52.5Q519.4 50.1 518 48.8Q516.6 47.4 513.6 47.4H510.7V58H513.2Q516 58 517.7 56.4Q519.4 54.8 519.4 52.5ZM541.8 84V37.8H555.7V73.1H571.6V84Z9:[\"$\",\"main\",null,{\"className\":\"flex min-h-dvh items-center justify-center px-4\",\"children\":[\"$\",\"div\",null,{\"className\":\"w-full max-w-sm\",\"children\":[[\"$\",\"div\",null,{\"className\":\"mb-6 flex flex-col items-center gap-2 text-fg\",\"children\":[\"$\",\"svg\",null,{\"role\":\"img\",\"aria-label\":\"ManageSARL\",\"viewBox\":\"0 0 591 120\",\"className\":\"w-auto h-12\",\"fill\":\"currentColor\",\"children\":[[\"$\",\"g\",null,{\"transform\":\"translate(-12.6 9.6) scale(4.2)\",\"children\":[[\"$\",\"rect\",null,{\"x\":\"3\",\"y\":\"3\",\"width\":\"8\",\"height\":\"8\",\"rx\":\"2\"}],[\"$\",\"rect\",null,{\"x\":\"13\",\"y\":\"3\",\"width\":\"8\",\"height\":\"5\",\"rx\":\"2\"}],[\"$\",\"rect\",null,{\"x\":\"13\",\"y\":\"10\",\"width\":\"8\",\"height\":\"11\",\"rx\":\"2\"}],[\"$\",\"rect\",null,{\"x\":\"3\",\"y\":\"13\",\"width\":\"8\",\"height\":\"8\",\"rx\":\"2\"}]]}],[\"$\",\"path\",null,{\"d\":\"$19\"}],[\"$\",\"path\",null,{\"fillRule\":\"evenodd\",\"d\":\"$1a\"}]]}]}],false,false,false,\"$L1b\",\"$undefined\",\"$L1c\",\"$L1d\",\"$L1e\"]}]}]\n20:\"/_next/static/chunks/15nr9_4-9gwqn.js\"\n21:I[59594,[\"$4\",\"$20\"],\"default\"]\n22:I[18846,[\"$4\",\"$20\"],\"Submit\"]\n23:I[22016,[\"$4\",\"$20\"],\"\"]\n1b:null\n1f:{\"id\":\"4002c33ee19b4044cf2ab0667a086f51db64a03feb\",\"bound\":null}\n1c:[\"$\",\"form\",null,{\"action\":\"$h1f\",\"className\":\"card space-y-4 p-5\",\"children\":[[\"$\",\"label\",null,{\"className\":\"block\",\"children\":[[\"$\",\"span\",null,{\"className\":\"label\",\"children\":\"Code entreprise\"}],[\"$\",\"input\",null,{\"name\":\"code\",\"className\":\"input\",\"defaultValue\":\"\",\"autoCapitalize\":\"none\",\"autoCorrect\":\"off\",\"placeholder\":\"Code de votre entreprise (obligatoire)\",\"required\":true,\"aria-required\":\"true\",\"aria-describedby\":\"code-help\"}],[\"$\",\"span\",null,{\"id\":\"code-help\",\"dir\":\"ltr\",\"className\":\"mt-1.5 block text-xs text-muted\",\"data-code-help\":true,\"children\":\"Votre code entreprise vous a été envoyé par e-mail lors de votre inscription.\"}]]}],[\"$\",\"details\",null,{\"className\":\"-mt-2 text-sm\",\"data-forgot\":true,\"children\":[[\"$\",\"summary\",null,{\"className\":\"cursor-pointer py-1 text-xs font-semibold text-volt select-none\",\"dir\":\"ltr\",\"children\":\"Code oublié ? Renvoyer par e-mail\"}],[\"$\",\"div\",null,{\"className\":\"mt-2 flex gap-2\",\"children\":[[\"$\",\"input\",null,{\"form\":\"resendform\",\"name\":\"email\",\"type\":\"email\",\"required\":true,\"className\":\"input min-w-0 flex-1\",\"placeholder\":\"Votre adresse e-mail\",\"aria-label\":\"Adresse e-mail\",\"autoComplete\":\"email\",\"dir\":\"ltr\"}],[\"$\",\"button\",null,{\"form\":\"resendform\",\"className\":\"btn-ghost shrink-0\",\"children\":\"Renvoyer mon code\"}]]}]]}],\"$undefined\",[\"$\",\"label\",null,{\"className\":\"block\",\"children\":[[\"$\",\"span\",null,{\"className\":\"label\",\"children\":\"Identifiant\"}],[\"$\",\"input\",null,{\"name\":\"username\",\"className\":\"input\",\"autoComplete\":\"username\",\"autoCapitalize\":\"none\",\"required\":true}]]}],[\"$\",\"label\",null,{\"className\":\"block\",\"children\":[[\"$\",\"span\",null,{\"className\":\"label\",\"children\":\"Mot de passe\"}],[\"$\",\"$L21\",null,{\"name\":\"password\",\"className\":\"input\",\"autoComplete\":\"current-password\",\"required\":true}]]}],\"$undefined\",[\"$\",\"$L22\",null,{\"className\":\"btn-primary w-full\",\"children\":\"Se connecter\"}],[\"$\",\"$L23\",null,{\"href\":\"/inscription\",\"className\":\"block py-0.5 text-center text-sm text-muted hover:text-fg\",\"children\":\"Pas encore de compte ? Essai gratuit 14 jours\"}],\"\"]}]\n24:{\"id\":\"402b51fcf2a61dadca3acc11346cf41b06d14101b6\",\"bound\":null}\n1d:[\"$\",\"form\",null,{\"id\":\"resendform\",\"action\":\"$h24\"}]\n1e:[\"$\",\"a\",null,{\"href\":\"https://managesarl.com/confidentialite\",\"target\":\"_blank\",\"rel\":\"noreferrer\",\"className\":\"mt-4 block py-1 text-center text-sm text-muted underline hover:text-fg\",\"data-privacy-link\":true,\"children\":\"Politique de Confidentialité\"}]\nf:[[\"$\",\"meta\",\"0\",{\"charSet\":\"utf-8\"}],[\"$\",\"meta\",\"1\",{\"name\":\"viewport\",\"content\":\"width=device-width, initial-scale=1, viewport-fit=cover\"}],[\"$\",\"meta\",\"2\",{\"name\":\"theme-color\",\"content\":\"#f1f6fc\",\"media\":\"(prefers-color-scheme: light)\"}],[\"$\",\"meta\",\"3\",{\"name\":\"theme-color\",\"content\":\"#080b11\",\"media\":\"(prefers-color-scheme: dark)\"}]]\n25:I[27201,[\"$4\"],\"IconMark\"]\nc:null\n12:[[\"$\",\"title\",\"0\",{\"children\":\"Connexion · ManageSARL\"}],[\"$\",\"meta\",\"1\",{\"name\":\"description\",\"content\":\"Gestion de stock, ventes et achats\"}],[\"$\",\"link\",\"2\",{\"rel\":\"manifest\",\"href\":\"/manifest.webmanifest\",\"crossOrigin\":\"$undefined\"}],[\"$\",\"meta\",\"3\",{\"name\":\"mobile-web-app-capable\",\"content\":\"yes\"}],[\"$\",\"meta\",\"4\",{\"name\":\"apple-mobile-web-app-title\",\"content\":\"ManageSARL\"}],[\"$\",\"meta\",\"5\",{\"name\":\"apple-mobile-web-app-status-bar-style\",\"content\":\"default\"}],[\"$\",\"link\",\"6\",{\"rel\":\"icon\",\"href\":\"/favicon.ico?v=4\",\"sizes\":\"16x16 32x32 48x48\",\"type\":\"image/x-icon\"}],[\"$\",\"link\",\"7\",{\"rel\":\"icon\",\"href\":\"/favicon.svg?v=4\",\"type\":\"image/svg+xml\"}],[\"$\",\"link\",\"8\",{\"rel\":\"icon\",\"href\":\"/icon.png?v=4\",\"sizes\":\"256x256\",\"type\":\"image/png\"}],[\"$\",\"link\",\"9\",{\"rel\":\"apple-touch-icon\",\"href\":\"/apple-touch-icon.png?v=4\",\"sizes\":\"180x180\",\"type\":\"image/png\"}],[\"$\",\"$L25\",\"10\",{}]]\n"])</script><script type="module" src="https://static.cloudflareinsights.com/beacon.min.js/vce701823e78c4301a35b7e07294d87301792088814092" integrity="sha512-UKNk8GbxkABxKcXYuLkO16EleLGUkcvJWtpSNmExE0Too3ZaFAxTscNWEc1OdAv5/BikHawapSCaiD2XCmp+Bw==" nonce="" data-cf-beacon="{&quot;version&quot;:&quot;2024.11.0&quot;,&quot;token&quot;:&quot;a7e4357436cf4d4d944f60e3ff029023&quot;,&quot;r&quot;:1,&quot;spa&quot;:2}" crossorigin="anonymous"></script>
<next-route-announcer style="position: absolute;"></next-route-announcer></body></html>
┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32]
└─$ ~/pwenv/bin/python - << 'EOF'
> import asyncio
> from playwright.async_api import async_playwright
>
> async def main():
>     async with async_playwright() as p:
>         b = await p.chromium.launch()
>         ctx = await b.new_context()
>         page = await ctx.new_page()
>         for url in ["https://app.managesarl.com/login", "https://demo.managesarl.com/login/enter"]:
>             resp = await page.goto(url, wait_until="domcontentloaded")
>             print(f"\n=== {url} -> {resp.status}")
>             for k, v in (await resp.all_headers()).items():
>                 print(f"  {k}: {v}")
>         await b.close()
> asyncio.run(main())
> EOF

=== https://app.managesarl.com/login -> 200
  alt-svc: h3=":443"; ma=86400
  cache-control: private, no-cache, no-store, max-age=0, must-revalidate
  cf-cache-status: DYNAMIC
  cf-ray: a6b5fa06bd29cb4b-MRS
  content-encoding: zstd
  content-security-policy: default-src 'self'; script-src 'self' 'unsafe-inline' https://cdnjs.cloudflare.com https://static.cloudflareinsights.com; worker-src 'self' blob: https://cdnjs.cloudflare.com; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; font-src 'self' data: https://fonts.gstatic.com; img-src 'self' data: blob: https:; media-src 'self' blob:; connect-src 'self' https://cdnjs.cloudflare.com https://generativelanguage.googleapis.com https://cloudflareinsights.com; frame-src 'self' blob:; object-src 'none'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'
  content-security-policy-report-only: default-src 'self'; script-src 'self' 'nonce-YTc5MjQwMjktZGUwYi00NDczLWIwMTUtN2Q4YjJkOWVkYzgw' https://cdnjs.cloudflare.com https://static.cloudflareinsights.com; worker-src 'self' blob: https://cdnjs.cloudflare.com; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; font-src 'self' data: https://fonts.gstatic.com; img-src 'self' data: blob: https:; media-src 'self' blob:; connect-src 'self' https://cdnjs.cloudflare.com https://generativelanguage.googleapis.com https://cloudflareinsights.com; frame-src 'self' blob:; object-src 'none'; base-uri 'self'; form-action 'self'; report-uri /api/csp-report
  content-type: text/html; charset=utf-8
  cross-origin-opener-policy: same-origin-allow-popups
  date: Thu, 17 Dec 2026 12:37:00 GMT
  link: </_next/static/media/53897e768d329f66-s.p.3t6q91iet4nsy.woff2>; rel=preload; as="font"; crossorigin=""; nonce="YTc5MjQwMjktZGUwYi00NDczLWIwMTUtN2Q4YjJkOWVkYzgw"; type="font/woff2", </_next/static/media/d8aeca813a9ab546-s.p.18rizl4rsrl42.woff2>; rel=preload; as="font"; crossorigin=""; nonce="YTc5MjQwMjktZGUwYi00NDczLWIwMTUtN2Q4YjJkOWVkYzgw"; type="font/woff2"
  nel: {"report_to":"cf-nel","success_fraction":0.0,"max_age":604800}
  permissions-policy: camera=(self), microphone=(), geolocation=()
  referrer-policy: strict-origin-when-cross-origin
  report-to: {"group":"cf-nel","max_age":604800,"endpoints":[{"url":"https://a.nel.cloudflare.com/report/v4?s=f%2Fn8fzRS3LprtMDVhw64AEUdHIzWkykSMFAxGxQYpUAcOXT0AHph0PlRVJTWeSeqOOj912tEuxWv89EZlElOG%2F0nPzhmJ0uCfdqQWnB5bXt9BMOnRv6F8HLr6CdVIKLh2u79KpI%3D"}]}
  server: cloudflare
  server-timing: cfCacheStatus;desc="DYNAMIC", cfEdge;dur=19,cfOrigin;dur=360
  strict-transport-security: max-age=31536000; includeSubDomains
  vary: rsc, next-router-state-tree, next-router-prefetch, next-router-segment-prefetch, Accept-Encoding
  x-content-type-options: nosniff
  x-frame-options: DENY
  x-turbo-charged-by: LiteSpeed

=== https://demo.managesarl.com/login/enter -> 200
  alt-svc: h3=":443"; ma=86400
  cache-control: private, no-cache, no-store, max-age=0, must-revalidate
  cf-cache-status: DYNAMIC
  cf-ray: a6b5fa323c70e6f0-MRS
  content-encoding: zstd
  content-security-policy: default-src 'self'; script-src 'self' 'unsafe-inline' https://cdnjs.cloudflare.com https://static.cloudflareinsights.com; worker-src 'self' blob: https://cdnjs.cloudflare.com; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; font-src 'self' data: https://fonts.gstatic.com; img-src 'self' data: blob: https:; media-src 'self' blob:; connect-src 'self' https://cdnjs.cloudflare.com https://generativelanguage.googleapis.com https://cloudflareinsights.com; frame-src 'self' blob:; object-src 'none'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'
  content-security-policy-report-only: default-src 'self'; script-src 'self' 'nonce-MjVhOTg1OTAtM2Q4Mi00MjNhLTk2MjktY2NkODQxOGU1ZTMy' https://cdnjs.cloudflare.com https://static.cloudflareinsights.com; worker-src 'self' blob: https://cdnjs.cloudflare.com; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; font-src 'self' data: https://fonts.gstatic.com; img-src 'self' data: blob: https:; media-src 'self' blob:; connect-src 'self' https://cdnjs.cloudflare.com https://generativelanguage.googleapis.com https://cloudflareinsights.com; frame-src 'self' blob:; object-src 'none'; base-uri 'self'; form-action 'self'; report-uri /api/csp-report
  content-type: text/html; charset=utf-8
  cross-origin-opener-policy: same-origin-allow-popups
  date: Thu, 17 Dec 2026 12:37:08 GMT
  link: </_next/static/media/53897e768d329f66-s.p.3t6q91iet4nsy.woff2>; rel=preload; as="font"; crossorigin=""; nonce="MjVhOTg1OTAtM2Q4Mi00MjNhLTk2MjktY2NkODQxOGU1ZTMy"; type="font/woff2", </_next/static/media/d8aeca813a9ab546-s.p.18rizl4rsrl42.woff2>; rel=preload; as="font"; crossorigin=""; nonce="MjVhOTg1OTAtM2Q4Mi00MjNhLTk2MjktY2NkODQxOGU1ZTMy"; type="font/woff2"
  nel: {"report_to":"cf-nel","success_fraction":0.0,"max_age":604800}
  permissions-policy: camera=(self), microphone=(), geolocation=()
  priority: u=0,i
  referrer-policy: strict-origin-when-cross-origin
  report-to: {"group":"cf-nel","max_age":604800,"endpoints":[{"url":"https://a.nel.cloudflare.com/report/v4?s=BULaLWIHK98XH51uoyFtZkb8kk4MYeuSakVDztXtjTei44s5QsHSlIgyW5CRNwpn1GJAZZBWl02IdkIejkkJl%2BLqNymOpvmRaEOfR06%2Flc7CJj1KKOxkuYUS4J0kMuQ46h4791FT"}]}
  server: cloudflare
  server-timing: cfCacheStatus;desc="DYNAMIC", cfEdge;dur=24,cfOrigin;dur=642, cfExtPri
  strict-transport-security: max-age=31536000; includeSubDomains
  vary: rsc, next-router-state-tree, next-router-prefetch, next-router-segment-prefetch, Accept-Encoding
  x-content-type-options: nosniff
  x-frame-options: DENY
  x-turbo-charged-by: LiteSpeed

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32]
└─$ mkdir -p app-js && cd app-js

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32/app-js]
└─$ grep -oE '/_next/static/chunks/[a-z0-9_-]+\.js' ~/app.html | sort -u | while read f; do
>   curl -sk -A "Mozilla/5.0" "https://app.managesarl.com$f" -o "$(basename $f)"
>
> ^C

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32/app-js]
└─$ grep -oE '/_next/static/chunks/[a-z0-9_-]+\.js' ~/app.html | sort -u | while read f; do
> curl -sk -A "Mozilla/5.0" "https://app.managesarl.com$f" -o "$(basename $f)"
> done
grep: /home/rednapster/app.html: No such file or directory

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32/app-js]
└─$ grep -hoE '"/[a-z0-9/_-]+"' *.js | sort -u | head -60
grep: *.js: No such file or directory

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32/app-js]
└─$ grep -hoE '(api|fetch|POST|DELETE|PATCH)[^,]{0,80}' *.js | sort -u | head -40
grep: *.js: No such file or directory

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32/app-js]
└─$ ~/pwenv/bin/python ~/fetch_site.py https://demo.managesarl.com/login/enter demo.html
TITLE: Tableau de bord · ManageSARL
URL: https://demo.managesarl.com/?entree=1

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32/app-js]
└─$ head -50 demo.html
<!DOCTYPE html><html lang="fr" dir="ltr" class="S_0dea_variable T9aC-a_variable light"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover"><link rel="stylesheet" href="/_next/static/chunks/0put1125alx5m.css" nonce="" data-precedence="next"><link rel="stylesheet" href="/_next/static/chunks/2vpormuop2qnv.css" nonce="" data-precedence="next"><link rel="preload" as="script" fetchpriority="low" nonce="" href="/_next/static/chunks/310vm2bl3xxpt.js"><script src="/_next/static/chunks/0u52r497rfyar.js" async="" nonce=""></script><script src="/_next/static/chunks/135ch7k38v3rr.js" async="" nonce=""></script><script src="/_next/static/chunks/3fosoh-pxeu6t.js" async="" nonce=""></script><script src="/_next/static/chunks/turbopack-077hmtqrhcoji.js" async="" nonce=""></script><script src="/_next/static/chunks/100bmt-ehf97i.js" async="" nonce=""></script><script src="/_next/static/chunks/3864f98sdnqe8.js" async="" nonce=""></script><script src="/_next/static/chunks/3kcyuikv8lvz3.js" async="" nonce=""></script><script src="/_next/static/chunks/3j--zgdrxq0f8.js" async="" nonce=""></script><script src="/_next/static/chunks/06z3oo8_pmp62.js" async="" nonce=""></script><script src="/_next/static/chunks/30l7-70lyt-zj.js" async="" nonce=""></script><script src="/_next/static/chunks/0nlztxm-yyb70.js" async="" nonce=""></script><meta name="theme-color" content="#f1f6fc" media="(prefers-color-scheme: light)"><meta name="theme-color" content="#080b11" media="(prefers-color-scheme: dark)"><title>Tableau de bord · ManageSARL</title><meta name="description" content="Gestion de stock, ventes et achats"><link rel="manifest" href="/manifest.webmanifest"><meta name="mobile-web-app-capable" content="yes"><meta name="apple-mobile-web-app-title" content="ManageSARL"><meta name="apple-mobile-web-app-status-bar-style" content="default"><link rel="icon" href="/favicon.ico?v=4" sizes="16x16 32x32 48x48" type="image/x-icon"><link rel="icon" href="/favicon.svg?v=4" type="image/svg+xml"><link rel="icon" href="/icon.png?v=4" sizes="256x256" type="image/png"><link rel="apple-touch-icon" href="/apple-touch-icon.png?v=4" sizes="180x180" type="image/png"><meta name="next-size-adjust" content=""><script nonce="">try{var t=localStorage.getItem('theme');if(t!=='dark'&&t!=='light')t=matchMedia('(prefers-color-scheme: dark)').matches?'dark':'light';document.documentElement.classList.add(t)}catch(e){}</script><script src="/_next/static/chunks/0cz1d0mv5g_q7.js" nomodule="" nonce=""></script><link rel="preload" href="/_next/static/media/53897e768d329f66-s.p.3t6q91iet4nsy.woff2" as="font" crossorigin="" nonce="" type="font/woff2"><link rel="preload" href="/_next/static/media/d8aeca813a9ab546-s.p.18rizl4rsrl42.woff2" as="font" crossorigin="" nonce="" type="font/woff2"></head><body><div hidden=""><!--$--><!--/$--></div><div class="bg-blobs" aria-hidden="true"><i></i><i></i><i></i></div><div class="min-h-dvh" style="--banner-h:28px"><div class="demo-banner no-print fixed inset-x-0 top-0 z-50 flex h-7 items-center justify-center bg-amber-400 px-3 text-center font-semibold text-black" data-demo-banner="true"><span><span>Démonstration · données fictives, effacées après 24 h</span> ·<!-- --> <a href="https://app.managesarl.com/inscription" class="underline" data-demo-cta="true">Essayer 14 jours gratuitement avec vos données</a></span></div><div aria-hidden="true" class="no-print pointer-events-none fixed inset-x-0 top-0 z-[70] h-[3px]"><div class="h-full bg-volt shadow-[0_0_10px_var(--volt)]" style="width: 0%; opacity: 0; transition: opacity 0.2s;"></div></div><div id="paper-defaults" hidden="" data-bl="a4" data-recu="a4" data-receipt="a5"></div><aside class="no-print glass fixed top-[calc(1rem+var(--banner-h,0px))] bottom-4 left-4 z-30 hidden w-60 flex-col gap-3 rounded-[28px] p-3 md:flex"><div class="pt-1"><a class="flex min-w-0 max-w-full items-center gap-2.5 overflow-hidden px-2 text-fg" data-brand="true" href="/"><div class="min-w-0 flex-1 overflow-hidden leading-tight"><svg role="img" aria-label="ManageSARL" viewBox="0 0 591 120" class="w-auto h-6 w-auto max-w-full" fill="currentColor"><g transform="translate(-12.6 9.6) scale(4.2)"><rect x="3" y="3" width="8" height="8" rx="2"></rect><rect x="13" y="3" width="8" height="5" rx="2"></rect><rect x="13" y="10" width="8" height="11" rx="2"></rect><rect x="3" y="13" width="8" height="8" rx="2"></rect></g><path d="M148.1 84V42.2Q148.1 40.7 148.6 33.6H148.4Q147.1 36.9 146.3 38.7L125.4 84H124.1L103.1 39Q102 36.8 101.1 33.4H100.9Q101.2 37.4 101.2 41.3V84H97.1V25.2H100.9L122.9 72.6Q123.1 73 123.3 73.7Q123.6 74.4 123.8 75.1Q124.3 76.1 124.7 77.4H125L125.4 76.1Q125.4 76 126.8 72.2L148.4 25.2H152V84ZM191.4 84V75.6H191.2Q189.2 79.9 185.4 82.5Q181.6 85 176.9 85Q170.9 85 167.4 81.7Q163.9 78.3 163.9 73.2Q163.9 62.2 178.5 59.9L191.4 58Q191.4 44.4 181.2 44.4Q174.3 44.4 167.7 50V45.4Q170.1 43.6 174.1 42.3Q178.1 41 181.6 41Q188.1 41 191.6 45Q195.2 49 195.2 56.7V84ZM179.8 63.1Q173.2 64 170.6 66.1Q167.9 68.2 167.9 73Q167.9 76.7 170.4 79.2Q172.9 81.6 177.3 81.6Q183.4 81.6 187.4 77.1Q191.4 72.6 191.4 65.5V61.4ZM236.4 84V59.6Q236.4 44.4 225.4 44.4Q219.4 44.4 215.5 48.9Q211.6 53.3 211.6 59.9V84H207.8V42H211.6V49.6H211.7Q216.3 41 226.1 41Q232.9 41 236.5 45.5Q240.1 50 240.1 58.4V84ZM277.9 84V75.6H277.7Q275.7 79.9 271.9 82.5Q268 85 263.3 85Q257.4 85 253.9 81.7Q250.4 78.3 250.4 73.2Q250.4 62.2 264.9 59.9L277.9 58Q277.9 44.4 267.7 44.4Q260.8 44.4 254.2 50V45.4Q256.5 43.6 260.5 42.3Q264.5 41 268.1 41Q274.5 41 278.1 45Q281.6 49 281.6 56.7V84ZM266.3 63.1Q259.7 64 257 66.1Q254.4 68.2 254.4 73Q254.4 76.7 256.8 79.2Q259.3 81.6 263.8 81.6Q269.8 81.6 273.8 77.1Q277.9 72.6 277.9 65.5V61.4ZM327.9 80.9Q327.9 92.7 322.7 98.2Q317.5 103.7 306.6 103.7Q300.5 103.7 294.1 100.5V96.6Q300.7 100.3 306.7 100.3Q324.1 100.3 324.1 81.9V76.5H323.9Q319 85 308.8 85Q301 85 296.1 79.4Q291.2 73.8 291.2 63.7Q291.2 53.7 296.5 47.3Q301.8 41 310.5 41Q319.7 41 323.9 48.6H324.1V42H327.9ZM324.1 58.1Q324.1 52.5 320.3 48.5Q316.6 44.4 310.6 44.4Q303.6 44.4 299.4 49.6Q295.2 54.8 295.2 63.4Q295.2 72 299 76.8Q302.9 81.6 309.3 81.6Q316 81.6 320.1 77.2Q324.1 72.8 324.1 66.4ZM342.2 63.2Q342.2 71.8 346.2 76.7Q350.2 81.6 357.2 81.6Q364.2 81.6 371 76.4V80.4Q364.4 85 356.4 85Q348.3 85 343.3 79.2Q338.3 73.4 338.3 62.8Q338.3 53.6 343.5 47.3Q348.7 41 357.1 41Q364.9 41 369.1 46.5Q373.3 52 373.3 61.5V63.2ZM369.4 59.7Q369.1 52.5 365.9 48.4Q362.6 44.4 356.9 44.4Q351 44.4 347.2 48.4Q343.3 52.3 342.4 59.7Z"></path><path fill-rule="evenodd" d="M401.0,16.0H577.0Q591.0,16.0 591.0,30.0V90.0Q591.0,104.0 577.0,104.0H401.0Q387.0,104.0 387.0,90.0V30.0Q387.0,16.0 401.0,16.0Z M441.6 70Q441.6 74.6 439.2 78Q436.7 81.5 432.3 83.1Q427.8 84.8 421.6 84.8Q414.3 84.8 408.3 82.4V69.7Q411.2 71.8 414.7 73.1Q418.2 74.4 421.2 74.4Q423.5 74.4 424.8 73.6Q426 72.8 426 71.2Q426 70.1 425.4 69.2Q424.8 68.4 423.5 67.6Q422.2 66.9 418.8 65.6Q407.6 61.3 407.6 51.7Q407.6 45 412.7 41Q417.8 37 426.4 37Q428.8 37 430.8 37.2Q432.9 37.4 434.5 37.7Q436.2 38 439.2 38.8V50.5Q433.4 47.4 427.7 47.4Q425.4 47.4 424 48.2Q422.6 49.1 422.6 50.6Q422.6 52.1 423.7 53Q424.8 54 428.5 55.5Q435.7 58.4 438.7 61.8Q441.6 65.3 441.6 70ZM476.2 84 474.2 75.5H460.4L458.2 84H443.2L459.1 37.8H476.4L491.4 84ZM467.5 47.8H467.2Q467.1 48.6 466.7 50.4Q466.3 52.2 462.8 65.6H471.6L468.4 53Q467.7 50.3 467.5 47.8ZM520.8 84 517.3 74Q516.3 71.1 514.7 69.4Q513.1 67.8 511.2 67.8H510.7V84H496.8V37.8H515.3Q525 37.8 529.6 41Q534.2 44.1 534.2 50.5Q534.2 55.3 531.5 58.5Q528.8 61.7 523.5 63.1V63.3Q526.5 64.2 528.4 66.2Q530.4 68.2 531.9 72.2L536.4 84ZM519.4 52.5Q519.4 50.1 518 48.8Q516.6 47.4 513.6 47.4H510.7V58H513.2Q516 58 517.7 56.4Q519.4 54.8 519.4 52.5ZM541.8 84V37.8H555.7V73.1H571.6V84Z"></path></svg></div></a></div><div class="flex items-center justify-between gap-2"><div dir="ltr" role="group" aria-label="Language / اللغة" data-lang-inline="" data-lang-switch="true" class="no-print inline-flex items-center gap-0.5 rounded-full bg-card/90 p-[3px] text-xs font-bold whitespace-nowrap shadow-sm ring-1 ring-line backdrop-blur  "><span class="flex pr-0.5 pl-1.5 text-volt "><svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><circle cx="12" cy="12" r="9.5"></circle><path d="M2.5 12h19M12 2.5c2.7 2.7 4 6 4 9.5s-1.3 6.8-4 9.5c-2.7-2.7-4-6-4-9.5s1.3-6.8 4-9.5z"></path></svg></span><button type="button" lang="fr" title="Français" aria-pressed="true" data-lang="fr" class="rounded-full px-2.5 py-1.5 leading-none transition bg-fg text-bg">FR</button><button type="button" lang="ar" title="العربية" aria-pressed="false" data-lang="ar" class="rounded-full px-2.5 py-1.5 leading-none transition text-muted hover:text-fg">العربية</button><button type="button" lang="en" title="English" aria-pressed="false" data-lang="en" class="rounded-full px-2.5 py-1.5 leading-none transition text-muted hover:text-fg">EN</button></div><button type="button" class="glass relative flex size-11 shrink-0 items-center justify-center rounded-full text-fg transition active:scale-90 " aria-label="Notifications" aria-expanded="false" data-notif-bell="true" translate="no"><svg xmlns="http://www.w3.org/2000/svg" width="19" height="19" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-bell" aria-hidden="true"><path d="M10.268 21a2 2 0 0 0 3.464 0"></path><path d="M3.262 15.326A1 1 0 0 0 4 17h16a1 1 0 0 0 .74-1.673C19.41 13.956 18 12.499 18 8A6 6 0 0 0 6 8c0 4.499-1.411 5.956-2.738 7.326"></path></svg><span class="absolute -top-0.5 -end-0.5 min-w-5 rounded-full bg-rose-600 px-1 text-center text-[11px] leading-5 font-bold text-white" data-notif-count="true">3</span></button></div><a class="btn-primary w-full" href="/scan"><svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-scan-line" aria-hidden="true"><path d="M3 7V5a2 2 0 0 1 2-2h2"></path><path d="M17 3h2a2 2 0 0 1 2 2v2"></path><path d="M21 17v2a2 2 0 0 1-2 2h-2"></path><path d="M7 21H5a2 2 0 0 1-2-2v-2"></path><path d="M7 12h10"></path></svg> Scanner un produit</a><form class="relative" action="/recherche"><svg xmlns="http://www.w3.org/2000/svg" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-search pointer-events-none absolute top-1/2 left-3.5 -translate-y-1/2 text-muted" aria-hidden="true"><path d="m21 21-4.34-4.34"></path><circle cx="11" cy="11" r="8"></circle></svg><input type="search" placeholder="Rechercher…" aria-keyshortcuts="Control+K Meta+K" class="input rounded-full pr-16 pl-9" name="q"><kbd translate="no" dir="ltr" class="kbd pointer-events-none absolute top-1/2 right-3 -translate-y-1/2 text-muted">Ctrl+K</kbd></form><div class="-mx-1 flex-1 overflow-y-auto px-1"><!--$--><nav class="relative space-y-0.5"><span aria-hidden="true" class="absolute top-0 left-0 rounded-full bg-volt-soft transition-[transform,height,width] duration-300 ease-[cubic-bezier(.2,.8,.2,1)]" style="transform: translate(0px, 0px); height: 40px; width: 214px;"></span><a data-active="true" class="relative flex items-center gap-3 rounded-full px-4 py-2.5 text-sm font-medium transition-colors text-volt" href="/"><svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-layout-dashboard" aria-hidden="true"><rect width="7" height="9" x="3" y="3" rx="1"></rect><rect width="7" height="5" x="14" y="3" rx="1"></rect><rect width="7" height="9" x="14" y="12" rx="1"></rect><rect width="7" height="5" x="3" y="16" rx="1"></rect></svg>Tableau de bord</a><a data-active="false" class="relative flex items-center gap-3 rounded-full px-4 py-2.5 text-sm font-medium transition-colors text-muted hover:text-fg" href="/apps"><svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-layout-grid" aria-hidden="true"><rect width="7" height="7" x="3" y="3" rx="1"></rect><rect width="7" height="7" x="14" y="3" rx="1"></rect><rect width="7" height="7" x="14" y="14" rx="1"></rect><rect width="7" height="7" x="3" y="14" rx="1"></rect></svg>Applications</a><div><div data-active="false" class="relative flex items-center" data-nav-group="/ventes"><a class="relative flex min-w-0 flex-1 items-center gap-3 rounded-full py-2.5 pl-4 text-sm font-medium transition-colors text-muted hover:text-fg" href="/ventes"><svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-receipt" aria-hidden="true"><path d="M12 17V7"></path><path d="M16 8h-6a2 2 0 0 0 0 4h4a2 2 0 0 1 0 4H8"></path><path d="M4 3a1 1 0 0 1 1-1 1.3 1.3 0 0 1 .7.2l.933.6a1.3 1.3 0 0 0 1.4 0l.934-.6a1.3 1.3 0 0 1 1.4 0l.933.6a1.3 1.3 0 0 0 1.4 0l.933-.6a1.3 1.3 0 0 1 1.4 0l.934.6a1.3 1.3 0 0 0 1.4 0l.933-.6A1.3 1.3 0 0 1 19 2a1 1 0 0 1 1 1v18a1 1 0 0 1-1 1 1.3 1.3 0 0 1-.7-.2l-.933-.6a1.3 1.3 0 0 0-1.4 0l-.934.6a1.3 1.3 0 0 1-1.4 0l-.933-.6a1.3 1.3 0 0 0-1.4 0l-.933.6a1.3 1.3 0 0 1-1.4 0l-.934-.6a1.3 1.3 0 0 0-1.4 0l-.933.6a1.3 1.3 0 0 1-.7.2 1 1 0 0 1-1-1z"></path></svg>Ventes</a><button type="button" aria-expanded="false" aria-label="Ventes" class="relative flex h-10 w-11 shrink-0 items-center justify-center rounded-full text-muted transition-colors hover:text-fg"><svg xmlns="http://www.w3.org/2000/svg" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-chevron-down transition-transform duration-300" aria-hidden="true"><path d="m6 9 6 6 6-6"></path></svg></button></div><div class="grid transition-[grid-template-rows] duration-300 ease-out" style="grid-template-rows:0fr"><div class="overflow-hidden" inert=""><div class="space-y-0.5 py-0.5 pl-5"><a data-active="false" class="relative flex items-center gap-2.5 rounded-full px-3.5 py-2 text-[13px] font-medium transition-colors text-muted hover:text-fg" href="/ventes?tab=devis"><svg xmlns="http://www.w3.org/2000/svg" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-file-pen-line lucide-file-signature" aria-hidden="true"><path d="M14.364 13.634a2 2 0 0 0-.506.854l-.837 2.87a.5.5 0 0 0 .62.62l2.87-.837a2 2 0 0 0 .854-.506l4.013-4.009a1 1 0 0 0-3.004-3.004z"></path><path d="M14.487 7.858A1 1 0 0 1 14 7V2"></path><path d="M20 19.645V20a2 2 0 0 1-2 2H6a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h8a2.4 2.4 0 0 1 1.704.706l2.516 2.516"></path><path d="M8 18h1"></path></svg>Devis</a><a data-active="false" class="relative flex items-center gap-2.5 rounded-full px-3.5 py-2 text-[13px] font-medium transition-colors text-muted hover:text-fg" href="/ventes?tab=proforma"><svg xmlns="http://www.w3.org/2000/svg" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-file-check" aria-hidden="true"><path d="M6 22a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h8a2.4 2.4 0 0 1 1.704.706l3.588 3.588A2.4 2.4 0 0 1 20 8v12a2 2 0 0 1-2 2z"></path><path d="M14 2v5a1 1 0 0 0 1 1h5"></path><path d="m9 15 2 2 4-4"></path></svg>Factures proforma</a><a data-active="false" class="relative flex items-center gap-2.5 rounded-full px-3.5 py-2 text-[13px] font-medium transition-colors text-muted hover:text-fg" href="/ventes?tab=bl"><svg xmlns="http://www.w3.org/2000/svg" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-truck" aria-hidden="true"><path d="M14 18V6a2 2 0 0 0-2-2H4a2 2 0 0 0-2 2v11a1 1 0 0 0 1 1h2"></path><path d="M15 18H9"></path><path d="M19 18h2a1 1 0 0 0 1-1v-3.65a1 1 0 0 0-.22-.624l-3.48-4.35A1 1 0 0 0 17.52 8H14"></path><circle cx="17" cy="18" r="2"></circle><circle cx="7" cy="18" r="2"></circle></svg>Bons de livraison</a><a data-active="false" class="relative flex items-center gap-2.5 rounded-full px-3.5 py-2 text-[13px] font-medium transition-colors text-muted hover:text-fg" href="/ventes?tab=factures"><svg xmlns="http://www.w3.org/2000/svg" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-file-text" aria-hidden="true"><path d="M6 22a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h8a2.4 2.4 0 0 1 1.704.706l3.588 3.588A2.4 2.4 0 0 1 20 8v12a2 2 0 0 1-2 2z"></path><path d="M14 2v5a1 1 0 0 0 1 1h5"></path><path d="M10 9H8"></path><path d="M16 13H8"></path><path d="M16 17H8"></path></svg>Factures</a><a data-active="false" class="relative flex items-center gap-2.5 rounded-full px-3.5 py-2 text-[13px] font-medium transition-colors text-muted hover:text-fg" href="/ventes?tab=avoirs"><svg xmlns="http://www.w3.org/2000/svg" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-file-minus" aria-hidden="true"><path d="M6 22a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h8a2.4 2.4 0 0 1 1.704.706l3.588 3.588A2.4 2.4 0 0 1 20 8v12a2 2 0 0 1-2 2z"></path><path d="M14 2v5a1 1 0 0 0 1 1h5"></path><path d="M9 15h6"></path></svg>Avoirs</a><a data-active="false" class="relative flex items-center gap-2.5 rounded-full px-3.5 py-2 text-[13px] font-medium transition-colors text-muted hover:text-fg" href="/ventes?tab=retours"><svg xmlns="http://www.w3.org/2000/svg" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-undo-2" aria-hidden="true"><path d="M9 14 4 9l5-5"></path><path d="M4 9h10.5a5.5 5.5 0 0 1 5.5 5.5a5.5 5.5 0 0 1-5.5 5.5H11"></path></svg>Bons de retour</a><a data-active="false" class="relative flex items-center gap-2.5 rounded-full px-3.5 py-2 text-[13px] font-medium transition-colors text-muted hover:text-fg" href="/pdv"><svg xmlns="http://www.w3.org/2000/svg" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-store" aria-hidden="true"><path d="M15 21v-5a1 1 0 0 0-1-1h-4a1 1 0 0 0-1 1v5"></path><path d="M17.774 10.31a1.12 1.12 0 0 0-1.549 0 2.5 2.5 0 0 1-3.451 0 1.12 1.12 0 0 0-1.548 0 2.5 2.5 0 0 1-3.452 0 1.12 1.12 0 0 0-1.549 0 2.5 2.5 0 0 1-3.77-3.248l2.889-4.184A2 2 0 0 1 7 2h10a2 2 0 0 1 1.653.873l2.895 4.192a2.5 2.5 0 0 1-3.774 3.244"></path><path d="M4 10.95V19a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2v-8.05"></path></svg>Caisse / POS</a></div></div></div></div><div><div data-active="false" class="relative flex items-center" data-nav-group="/achats"><a class="relative flex min-w-0 flex-1 items-center gap-3 rounded-full py-2.5 pl-4 text-sm font-medium transition-colors text-muted hover:text-fg" href="/achats"><svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-shopping-cart" aria-hidden="true"><path d="m2.05 2.05 1.099-.028a1 1 0 0 1 1.008.815l2.69 14.347A1 1 0 0 0 7.83 18H18"></path><path d="M4.563 5h16.435a1 1 0 0 1 .981 1.204l-1.026 6.226A2 2 0 0 1 18.962 14H6.25"></path><circle cx="18" cy="20" r="2"></circle><circle cx="8" cy="20" r="2"></circle></svg>Achats</a><button type="button" aria-expanded="false" aria-label="Achats" class="relative flex h-10 w-11 shrink-0 items-center justify-center rounded-full text-muted transition-colors hover:text-fg"><svg xmlns="http://www.w3.org/2000/svg" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-chevron-down transition-transform duration-300" aria-hidden="true"><path d="m6 9 6 6 6-6"></path></svg></button></div><div class="grid transition-[grid-template-rows] duration-300 ease-out" style="grid-template-rows:0fr"><div class="overflow-hidden" inert=""><div class="space-y-0.5 py-0.5 pl-5"><a data-active="false" class="relative flex items-center gap-2.5 rounded-full px-3.5 py-2 text-[13px] font-medium transition-colors text-muted hover:text-fg" href="/achats?tab=demandes"><svg xmlns="http://www.w3.org/2000/svg" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-file-search" aria-hidden="true"><path d="M6 22a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h8a2.4 2.4 0 0 1 1.704.706l3.588 3.588A2.4 2.4 0 0 1 20 8v12a2 2 0 0 1-2 2z"></path><path d="M14 2v5a1 1 0 0 0 1 1h5"></path><circle cx="11.5" cy="14.5" r="2.5"></circle><path d="M13.3 16.3 15 18"></path></svg>Demandes de prix</a><a data-active="false" class="relative flex items-center gap-2.5 rounded-full px-3.5 py-2 text-[13px] font-medium transition-colors text-muted hover:text-fg" href="/achats?tab=commandes"><svg xmlns="http://www.w3.org/2000/svg" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-clipboard-list" aria-hidden="true"><rect width="8" height="4" x="8" y="2" rx="1" ry="1"></rect><path d="M16 4h2a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2H6a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2h2"></path><path d="M12 11h4"></path><path d="M12 16h4"></path><path d="M8 11h.01"></path><path d="M8 16h.01"></path></svg>Bons de commande</a><a data-active="false" class="relative flex items-center gap-2.5 rounded-full px-3.5 py-2 text-[13px] font-medium transition-colors text-muted hover:text-fg" href="/achats?tab=receptions"><svg xmlns="http://www.w3.org/2000/svg" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-package-check" aria-hidden="true"><path d="M12 22V12"></path><path d="m16 17 2 2 4-4"></path><path d="M21 11.127V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.729l7 4a2 2 0 0 0 2 .001l1.32-.753"></path><path d="M3.29 7 12 12l8.71-5"></path><path d="m7.5 4.27 8.997 5.148"></path></svg>Bons de réception</a><a data-active="false" class="relative flex items-center gap-2.5 rounded-full px-3.5 py-2 text-[13px] font-medium transition-colors text-muted hover:text-fg" href="/achats?tab=retours"><svg xmlns="http://www.w3.org/2000/svg" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-undo-2" aria-hidden="true"><path d="M9 14 4 9l5-5"></path><path d="M4 9h10.5a5.5 5.5 0 0 1 5.5 5.5a5.5 5.5 0 0 1-5.5 5.5H11"></path></svg>Bons de retour</a><a data-active="false" class="relative flex items-center gap-2.5 rounded-full px-3.5 py-2 text-[13px] font-medium transition-colors text-muted hover:text-fg" href="/fournisseurs"><svg xmlns="http://www.w3.org/2000/svg" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-truck" aria-hidden="true"><path d="M14 18V6a2 2 0 0 0-2-2H4a2 2 0 0 0-2 2v11a1 1 0 0 0 1 1h2"></path><path d="M15 18H9"></path><path d="M19 18h2a1 1 0 0 0 1-1v-3.65a1 1 0 0 0-.22-.624l-3.48-4.35A1 1 0 0 0 17.52 8H14"></path><circle cx="17" cy="18" r="2"></circle><circle cx="7" cy="18" r="2"></circle></svg>Fournisseurs</a><a data-active="false" class="relative flex items-center gap-2.5 rounded-full px-3.5 py-2 text-[13px] font-medium transition-colors text-muted hover:text-fg" href="/achats/factures-fournisseurs"><svg xmlns="http://www.w3.org/2000/svg" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-file-input" aria-hidden="true"><path d="M4 11V4a2 2 0 0 1 2-2h8a2.4 2.4 0 0 1 1.706.706l3.588 3.588A2.4 2.4 0 0 1 20 8v12a2 2 0 0 1-2 2H6a2 2 0 0 1-2-2v-1"></path><path d="M14 2v5a1 1 0 0 0 1 1h5"></path><path d="M2 15h10"></path><path d="m9 18 3-3-3-3"></path></svg><span class="flex min-w-0 flex-col leading-tight"><span class="truncate">Factures Fournisseurs</span><span class="mt-0.5 block w-fit rounded-full bg-amber-500/15 px-1.5 py-px text-[9px] leading-tight font-bold text-amber-700 dark:text-amber-300" data-soon="true">Bientôt • Business Pro</span></span></a></div></div></div></div><div><div data-active="false" class="relative flex items-center" data-nav-group="/stock"><a class="relative flex min-w-0 flex-1 items-center gap-3 rounded-full py-2.5 pl-4 text-sm font-medium transition-colors text-muted hover:text-fg" href="/stock"><svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-boxes" aria-hidden="true"><path d="M2.97 12.92A2 2 0 0 0 2 14.63v3.24a2 2 0 0 0 .97 1.71l3 1.8a2 2 0 0 0 2.06 0L12 19v-5.5l-5-3-4.03 2.42Z"></path><path d="m7 16.5-4.74-2.85"></path><path d="m7 16.5 5-3"></path><path d="M7 16.5v5.17"></path><path d="M12 13.5V19l3.97 2.38a2 2 0 0 0 2.06 0l3-1.8a2 2 0 0 0 .97-1.71v-3.24a2 2 0 0 0-.97-1.71L17 10.5l-5 3Z"></path><path d="m17 16.5-5-3"></path><path d="m17 16.5 4.74-2.85"></path><path d="M17 16.5v5.17"></path><path d="M7.97 4.42A2 2 0 0 0 7 6.13v4.37l5 3 5-3V6.13a2 2 0 0 0-.97-1.71l-3-1.8a2 2 0 0 0-2.06 0l-3 1.8Z"></path><path d="M12 8 7.26 5.15"></path><path d="m12 8 4.74-2.85"></path><path d="M12 13.5V8"></path></svg>Stock</a><button type="button" aria-expanded="false" aria-label="Stock" class="relative flex h-10 w-11 shrink-0 items-center justify-center rounded-full text-muted transition-colors hover:text-fg"><svg xmlns="http://www.w3.org/2000/svg" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-chevron-down transition-transform duration-300" aria-hidden="true"><path d="m6 9 6 6 6-6"></path></svg></button></div><div class="grid transition-[grid-template-rows] duration-300 ease-out" style="grid-template-rows:0fr"><div class="overflow-hidden" inert=""><div class="space-y-0.5 py-0.5 pl-5"><a data-active="false" class="relative flex items-center gap-2.5 rounded-full px-3.5 py-2 text-[13px] font-medium transition-colors text-muted hover:text-fg" href="/produits"><svg xmlns="http://www.w3.org/2000/svg" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-package" aria-hidden="true"><path d="M11 21.73a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73z"></path><path d="M12 22V12"></path><polyline points="3.29 7 12 12 20.71 7"></polyline><path d="m7.5 4.27 9 5.15"></path></svg>Produits / Catalogue</a><a data-active="false" class="relative flex items-center gap-2.5 rounded-full px-3.5 py-2 text-[13px] font-medium transition-colors text-muted hover:text-fg" href="/stock?tab=mouvements"><svg xmlns="http://www.w3.org/2000/svg" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-arrow-left-right" aria-hidden="true"><path d="M8 3 4 7l4 4"></path><path d="M4 7h16"></path><path d="m16 21 4-4-4-4"></path><path d="M20 17H4"></path></svg>Mouvements de stock</a><a data-active="false" class="relative flex items-center gap-2.5 rounded-full px-3.5 py-2 text-[13px] font-medium transition-colors text-muted hover:text-fg" href="/stock/inventaire"><svg xmlns="http://www.w3.org/2000/svg" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-clipboard-check" aria-hidden="true"><rect width="8" height="4" x="8" y="2" rx="1" ry="1"></rect><path d="M16 4h2a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2H6a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2h2"></path><path d="m9 14 2 2 4-4"></path></svg>Inventaire</a><a data-active="false" class="relative flex items-center gap-2.5 rounded-full px-3.5 py-2 text-[13px] font-medium transition-colors text-muted hover:text-fg" href="/depots"><svg xmlns="http://www.w3.org/2000/svg" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-warehouse" aria-hidden="true"><path d="M18 21V10a1 1 0 0 0-1-1H7a1 1 0 0 0-1 1v11"></path><path d="M22 19a2 2 0 0 1-2 2H4a2 2 0 0 1-2-2V8a2 2 0 0 1 1.132-1.803l7.95-3.974a2 2 0 0 1 1.837 0l7.948 3.974A2 2 0 0 1 22 8z"></path><path d="M6 13h12"></path><path d="M6 17h12"></path></svg>Dépôts</a></div></div></div></div><div><div data-active="false" class="relative flex items-center" data-nav-group="/clients"><a class="relative flex min-w-0 flex-1 items-center gap-3 rounded-full py-2.5 pl-4 text-sm font-medium transition-colors text-muted hover:text-fg" href="/clients"><svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-users" aria-hidden="true"><path d="M16 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2"></path><path d="M16 3.128a4 4 0 0 1 0 7.744"></path><path d="M22 21v-2a4 4 0 0 0-3-3.87"></path><circle cx="9" cy="7" r="4"></circle></svg>Clients</a><button type="button" aria-expanded="false" aria-label="Clients" class="relative flex h-10 w-11 shrink-0 items-center justify-center rounded-full text-muted transition-colors hover:text-fg"><svg xmlns="http://www.w3.org/2000/svg" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-chevron-down transition-transform duration-300" aria-hidden="true"><path d="m6 9 6 6 6-6"></path></svg></button></div><div class="grid transition-[grid-template-rows] duration-300 ease-out" style="grid-template-rows:0fr"><div class="overflow-hidden" inert=""><div class="space-y-0.5 py-0.5 pl-5"><a data-active="false" class="relative flex items-center gap-2.5 rounded-full px-3.5 py-2 text-[13px] font-medium transition-colors text-muted hover:text-fg" href="/clients?tab=liste"><svg xmlns="http://www.w3.org/2000/svg" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-users" aria-hidden="true"><path d="M16 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2"></path><path d="M16 3.128a4 4 0 0 1 0 7.744"></path><path d="M22 21v-2a4 4 0 0 0-3-3.87"></path><circle cx="9" cy="7" r="4"></circle></svg>Liste des clients</a><a data-active="false" class="relative flex items-center gap-2.5 rounded-full px-3.5 py-2 text-[13px] font-medium transition-colors text-muted hover:text-fg" href="/clients/recu"><svg xmlns="http://www.w3.org/2000/svg" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-hand-coins" aria-hidden="true"><path d="M11 15h2a2 2 0 1 0 0-4h-3c-.6 0-1.1.2-1.4.6L3 17"></path><path d="m7 21 1.6-1.4c.3-.4.8-.6 1.4-.6h4c1.1 0 2.1-.4 2.8-1.2l4.6-4.4a2 2 0 0 0-2.75-2.91l-4.2 3.9"></path><path d="m2 16 6 6"></path><circle cx="16" cy="9" r="2.9"></circle><circle cx="6" cy="5" r="3"></circle></svg>Reçu de paiement</a><a data-active="false" class="relative flex items-center gap-2.5 rounded-full px-3.5 py-2 text-[13px] font-medium transition-colors text-muted hover:text-fg" href="/clients/releve"><svg xmlns="http://www.w3.org/2000/svg" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-scroll-text" aria-hidden="true"><path d="M15 12h-5"></path><path d="M15 8h-5"></path><path d="M19 17V5a2 2 0 0 0-2-2H4"></path><path d="M8 21h12a2 2 0 0 0 2-2v-1a1 1 0 0 0-1-1H11a1 1 0 0 0-1 1v1a2 2 0 1 1-4 0V5a2 2 0 1 0-4 0v2a1 1 0 0 0 1 1h3"></path></svg>Relevé de compte</a><a data-active="false" class="relative flex items-center gap-2.5 rounded-full px-3.5 py-2 text-[13px] font-medium transition-colors text-muted hover:text-fg" href="/clients/note"><svg xmlns="http://www.w3.org/2000/svg" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-building-complex lucide-building-2" aria-hidden="true"><path d="M10 12h4"></path><path d="M10 8h4"></path><path d="M14 21v-3a2 2 0 0 0-4 0v3"></path><path d="M6 10H4a2 2 0 0 0-2 2v7a2 2 0 0 0 2 2h16a2 2 0 0 0 2-2V9a2 2 0 0 0-2-2h-2"></path><path d="M6 21V5a2 2 0 0 1 2-2h8a2 2 0 0 1 2 2v16"></path></svg>Note d’information</a><a data-active="false" class="relative flex items-center gap-2.5 rounded-full px-3.5 py-2 text-[13px] font-medium transition-colors text-muted hover:text-fg" href="/clients/rappel"><svg xmlns="http://www.w3.org/2000/svg" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-bell-ring" aria-hidden="true"><path d="M10.268 21a2 2 0 0 0 3.464 0"></path><path d="M22 8c0-2.3-.8-4.3-2-6"></path><path d="M3.262 15.326A1 1 0 0 0 4 17h16a1 1 0 0 0 .74-1.673C19.41 13.956 18 12.499 18 8A6 6 0 0 0 6 8c0 4.499-1.411 5.956-2.738 7.326"></path><path d="M4 2C2.8 3.7 2 5.7 2 8"></path></svg>Rappel de paiement</a></div></div></div></div><a data-active="false" class="relative flex items-center gap-3 rounded-full px-4 py-2.5 text-sm font-medium transition-colors text-muted hover:text-fg" href="/contrats"><svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-scroll-text" aria-hidden="true"><path d="M15 12h-5"></path><path d="M15 8h-5"></path><path d="M19 17V5a2 2 0 0 0-2-2H4"></path><path d="M8 21h12a2 2 0 0 0 2-2v-1a1 1 0 0 0-1-1H11a1 1 0 0 0-1 1v1a2 2 0 1 1-4 0V5a2 2 0 1 0-4 0v2a1 1 0 0 0 1 1h3"></path></svg>Contrats</a><a data-active="false" class="relative flex items-center gap-3 rounded-full px-4 py-2.5 text-sm font-medium transition-colors text-muted hover:text-fg" href="/depenses"><svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-wallet" aria-hidden="true"><path d="M19 7V4a1 1 0 0 0-1-1H5a2 2 0 0 0 0 4h15a1 1 0 0 1 1 1v4h-3a2 2 0 0 0 0 4h3a1 1 0 0 0 1-1v-2a1 1 0 0 0-1-1"></path><path d="M3 5v14a2 2 0 0 0 2 2h15a1 1 0 0 0 1-1v-4"></path></svg>Dépenses</a><a data-active="false" class="relative flex items-center gap-3 rounded-full px-4 py-2.5 text-sm font-medium transition-colors text-muted hover:text-fg" href="/comptabilite"><svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-calculator" aria-hidden="true"><rect width="16" height="20" x="4" y="2" rx="2"></rect><line x1="8" x2="16" y1="6" y2="6"></line><line x1="16" x2="16" y1="14" y2="18"></line><path d="M16 10h.01"></path><path d="M12 10h.01"></path><path d="M8 10h.01"></path><path d="M12 14h.01"></path><path d="M8 14h.01"></path><path d="M12 18h.01"></path><path d="M8 18h.01"></path></svg><span class="flex min-w-0 flex-col leading-tight"><span class="truncate">Comptabilité</span><span class="mt-0.5 block w-fit rounded-full bg-amber-500/15 px-1.5 py-px text-[9px] leading-tight font-bold text-amber-700 dark:text-amber-300" data-soon="true">Bientôt • Business Pro</span></span></a><a data-active="false" class="relative flex items-center gap-3 rounded-full px-4 py-2.5 text-sm font-medium transition-colors text-muted hover:text-fg" href="/rapports"><svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-chart-column lucide-bar-chart-3" aria-hidden="true"><path d="M3 3v16a2 2 0 0 0 2 2h16"></path><path d="M18 17V9"></path><path d="M13 17V5"></path><path d="M8 17v-3"></path></svg>Rapports</a><a data-active="false" class="relative flex items-center gap-3 rounded-full px-4 py-2.5 text-sm font-medium transition-colors text-muted hover:text-fg" href="/parametres"><svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-settings" aria-hidden="true"><path d="M9.671 4.136a2.34 2.34 0 0 1 4.659 0 2.34 2.34 0 0 0 3.319 1.915 2.34 2.34 0 0 1 2.33 4.033 2.34 2.34 0 0 0 0 3.831 2.34 2.34 0 0 1-2.33 4.033 2.34 2.34 0 0 0-3.319 1.915 2.34 2.34 0 0 1-4.659 0 2.34 2.34 0 0 0-3.32-1.915 2.34 2.34 0 0 1-2.33-4.033 2.34 2.34 0 0 0 0-3.831A2.34 2.34 0 0 1 6.35 6.051a2.34 2.34 0 0 0 3.319-1.915"></path><circle cx="12" cy="12" r="3"></circle></svg>Paramètres</a><a data-active="false" class="relative flex items-center gap-3 rounded-full px-4 py-2.5 text-sm font-medium transition-colors text-muted hover:text-fg" href="/abonnement"><svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-credit-card" aria-hidden="true"><rect width="20" height="14" x="2" y="5" rx="2"></rect><line x1="2" x2="22" y1="10" y2="10"></line><path d="M6 14h2"></path></svg>Mon abonnement</a></nav><!--/$--></div><div class="flex items-center gap-3 border-t border-line pt-3"><span class="flex size-9 shrink-0 items-center justify-center rounded-full bg-volt text-sm font-bold text-white shadow-[0_6px_16px_-6px_var(--volt)]">V</span><div class="min-w-0 flex-1"><div class="truncate text-sm font-semibold">Visiteur</div><div class="text-xs text-muted">Administrateur</div></div><button type="button" class="rounded-full p-2 text-muted transition hover:bg-sunken hover:text-fg" title="Mode nuit" aria-label="Passer en mode nuit"><svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-moon" aria-hidden="true"><path d="M20.985 12.486a9 9 0 1 1-9.473-9.472c.405-.022.617.46.402.803a6 6 0 0 0 8.268 8.268c.344-.215.825-.004.803.401"></path></svg></button><form data-demo-allow="1" action="" enctype="multipart/form-data" method="POST"><input type="hidden" name="$ACTION_ID_002b3fc6d67818007263453b8165ac7ac73dbda0e5"><button class="rounded-full p-2 text-muted transition hover:bg-sunken hover:text-fg" title="Déconnexion" aria-label="Déconnexion"><svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-log-out" aria-hidden="true"><path d="m16 17 5-5-5-5"></path><path d="M21 12H9"></path><path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4"></path></svg></button></form></div></aside><header class="no-print sticky top-[var(--banner-h,0px)] z-30 flex items-center justify-between px-4 pb-2 transition-[background,box-shadow] duration-300 md:hidden " style="padding-top:max(0.75rem, env(safe-area-inset-top))"><div class="min-w-0 shrink overflow-hidden"><a class="flex min-w-0 max-w-full items-center gap-2.5 overflow-hidden px-2 text-fg" data-brand="true" href="/"><div class="min-w-0 flex-1 overflow-hidden leading-tight"><svg role="img" aria-label="ManageSARL" viewBox="0 0 591 120" class="w-auto h-6 w-auto max-w-full" fill="currentColor"><g transform="translate(-12.6 9.6) scale(4.2)"><rect x="3" y="3" width="8" height="8" rx="2"></rect><rect x="13" y="3" width="8" height="5" rx="2"></rect><rect x="13" y="10" width="8" height="11" rx="2"></rect><rect x="3" y="13" width="8" height="8" rx="2"></rect></g><path d="M148.1 84V42.2Q148.1 40.7 148.6 33.6H148.4Q147.1 36.9 146.3 38.7L125.4 84H124.1L103.1 39Q102 36.8 101.1 33.4H100.9Q101.2 37.4 101.2 41.3V84H97.1V25.2H100.9L122.9 72.6Q123.1 73 123.3 73.7Q123.6 74.4 123.8 75.1Q124.3 76.1 124.7 77.4H125L125.4 76.1Q125.4 76 126.8 72.2L148.4 25.2H152V84ZM191.4 84V75.6H191.2Q189.2 79.9 185.4 82.5Q181.6 85 176.9 85Q170.9 85 167.4 81.7Q163.9 78.3 163.9 73.2Q163.9 62.2 178.5 59.9L191.4 58Q191.4 44.4 181.2 44.4Q174.3 44.4 167.7 50V45.4Q170.1 43.6 174.1 42.3Q178.1 41 181.6 41Q188.1 41 191.6 45Q195.2 49 195.2 56.7V84ZM179.8 63.1Q173.2 64 170.6 66.1Q167.9 68.2 167.9 73Q167.9 76.7 170.4 79.2Q172.9 81.6 177.3 81.6Q183.4 81.6 187.4 77.1Q191.4 72.6 191.4 65.5V61.4ZM236.4 84V59.6Q236.4 44.4 225.4 44.4Q219.4 44.4 215.5 48.9Q211.6 53.3 211.6 59.9V84H207.8V42H211.6V49.6H211.7Q216.3 41 226.1 41Q232.9 41 236.5 45.5Q240.1 50 240.1 58.4V84ZM277.9 84V75.6H277.7Q275.7 79.9 271.9 82.5Q268 85 263.3 85Q257.4 85 253.9 81.7Q250.4 78.3 250.4 73.2Q250.4 62.2 264.9 59.9L277.9 58Q277.9 44.4 267.7 44.4Q260.8 44.4 254.2 50V45.4Q256.5 43.6 260.5 42.3Q264.5 41 268.1 41Q274.5 41 278.1 45Q281.6 49 281.6 56.7V84ZM266.3 63.1Q259.7 64 257 66.1Q254.4 68.2 254.4 73Q254.4 76.7 256.8 79.2Q259.3 81.6 263.8 81.6Q269.8 81.6 273.8 77.1Q277.9 72.6 277.9 65.5V61.4ZM327.9 80.9Q327.9 92.7 322.7 98.2Q317.5 103.7 306.6 103.7Q300.5 103.7 294.1 100.5V96.6Q300.7 100.3 306.7 100.3Q324.1 100.3 324.1 81.9V76.5H323.9Q319 85 308.8 85Q301 85 296.1 79.4Q291.2 73.8 291.2 63.7Q291.2 53.7 296.5 47.3Q301.8 41 310.5 41Q319.7 41 323.9 48.6H324.1V42H327.9ZM324.1 58.1Q324.1 52.5 320.3 48.5Q316.6 44.4 310.6 44.4Q303.6 44.4 299.4 49.6Q295.2 54.8 295.2 63.4Q295.2 72 299 76.8Q302.9 81.6 309.3 81.6Q316 81.6 320.1 77.2Q324.1 72.8 324.1 66.4ZM342.2 63.2Q342.2 71.8 346.2 76.7Q350.2 81.6 357.2 81.6Q364.2 81.6 371 76.4V80.4Q364.4 85 356.4 85Q348.3 85 343.3 79.2Q338.3 73.4 338.3 62.8Q338.3 53.6 343.5 47.3Q348.7 41 357.1 41Q364.9 41 369.1 46.5Q373.3 52 373.3 61.5V63.2ZM369.4 59.7Q369.1 52.5 365.9 48.4Q362.6 44.4 356.9 44.4Q351 44.4 347.2 48.4Q343.3 52.3 342.4 59.7Z"></path><path fill-rule="evenodd" d="M401.0,16.0H577.0Q591.0,16.0 591.0,30.0V90.0Q591.0,104.0 577.0,104.0H401.0Q387.0,104.0 387.0,90.0V30.0Q387.0,16.0 401.0,16.0Z M441.6 70Q441.6 74.6 439.2 78Q436.7 81.5 432.3 83.1Q427.8 84.8 421.6 84.8Q414.3 84.8 408.3 82.4V69.7Q411.2 71.8 414.7 73.1Q418.2 74.4 421.2 74.4Q423.5 74.4 424.8 73.6Q426 72.8 426 71.2Q426 70.1 425.4 69.2Q424.8 68.4 423.5 67.6Q422.2 66.9 418.8 65.6Q407.6 61.3 407.6 51.7Q407.6 45 412.7 41Q417.8 37 426.4 37Q428.8 37 430.8 37.2Q432.9 37.4 434.5 37.7Q436.2 38 439.2 38.8V50.5Q433.4 47.4 427.7 47.4Q425.4 47.4 424 48.2Q422.6 49.1 422.6 50.6Q422.6 52.1 423.7 53Q424.8 54 428.5 55.5Q435.7 58.4 438.7 61.8Q441.6 65.3 441.6 70ZM476.2 84 474.2 75.5H460.4L458.2 84H443.2L459.1 37.8H476.4L491.4 84ZM467.5 47.8H467.2Q467.1 48.6 466.7 50.4Q466.3 52.2 462.8 65.6H471.6L468.4 53Q467.7 50.3 467.5 47.8ZM520.8 84 517.3 74Q516.3 71.1 514.7 69.4Q513.1 67.8 511.2 67.8H510.7V84H496.8V37.8H515.3Q525 37.8 529.6 41Q534.2 44.1 534.2 50.5Q534.2 55.3 531.5 58.5Q528.8 61.7 523.5 63.1V63.3Q526.5 64.2 528.4 66.2Q530.4 68.2 531.9 72.2L536.4 84ZM519.4 52.5Q519.4 50.1 518 48.8Q516.6 47.4 513.6 47.4H510.7V58H513.2Q516 58 517.7 56.4Q519.4 54.8 519.4 52.5ZM541.8 84V37.8H555.7V73.1H571.6V84Z"></path></svg></div></a></div><div class="flex shrink-0 items-center gap-1.5"><div dir="ltr" role="group" aria-label="Language / اللغة" data-lang-inline="" data-lang-switch="true" class="no-print inline-flex items-center gap-0.5 rounded-full bg-card/90 p-[3px] text-xs font-bold whitespace-nowrap shadow-sm ring-1 ring-line backdrop-blur  "><span class="flex pr-0.5 pl-1.5 text-volt max-[420px]:hidden"><svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><circle cx="12" cy="12" r="9.5"></circle><path d="M2.5 12h19M12 2.5c2.7 2.7 4 6 4 9.5s-1.3 6.8-4 9.5c-2.7-2.7-4-6-4-9.5s1.3-6.8 4-9.5z"></path></svg></span><button type="button" lang="fr" title="Français" aria-pressed="true" data-lang="fr" class="rounded-full px-2 py-1.5 max-[420px]:px-1.5 leading-none transition bg-fg text-bg">FR</button><button type="button" lang="ar" title="العربية" aria-pressed="false" data-lang="ar" class="rounded-full px-2 py-1.5 max-[420px]:px-1.5 leading-none transition text-muted hover:text-fg">العربية</button><button type="button" lang="en" title="English" aria-pressed="false" data-lang="en" class="rounded-full px-2 py-1.5 max-[420px]:px-1.5 leading-none transition text-muted hover:text-fg">EN</button></div><button type="button" class="glass relative flex size-11 shrink-0 items-center justify-center rounded-full text-fg transition active:scale-90 " aria-label="Notifications" aria-expanded="false" data-notif-bell="true" translate="no"><svg xmlns="http://www.w3.org/2000/svg" width="19" height="19" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-bell" aria-hidden="true"><path d="M10.268 21a2 2 0 0 0 3.464 0"></path><path d="M3.262 15.326A1 1 0 0 0 4 17h16a1 1 0 0 0 .74-1.673C19.41 13.956 18 12.499 18 8A6 6 0 0 0 6 8c0 4.499-1.411 5.956-2.738 7.326"></path></svg><span class="absolute -top-0.5 -end-0.5 min-w-5 rounded-full bg-rose-600 px-1 text-center text-[11px] leading-5 font-bold text-white" data-notif-count="true">3</span></button><a class="glass flex size-11 items-center justify-center rounded-full text-fg transition active:scale-90" aria-label="Rechercher" href="/recherche"><svg xmlns="http://www.w3.org/2000/svg" width="19" height="19" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-search" aria-hidden="true"><path d="m21 21-4.34-4.34"></path><circle cx="11" cy="11" r="8"></circle></svg></a></div></header><nav class="no-print glass fixed left-1/2 z-30 w-[calc(100%-24px)] max-w-md -translate-x-1/2 rounded-full p-1.5 md:hidden" style="bottom:calc(12px + env(safe-area-inset-bottom))"><div class="relative grid grid-cols-5"><span aria-hidden="true" class="absolute inset-y-0 left-0 rounded-full bg-volt shadow-[0_8px_18px_-8px_var(--volt)] transition-[transform,width] duration-500 ease-[cubic-bezier(.2,.8,.2,1)]" style="transform: translateX(0px); width: 0px;"></span><a data-active="true" class="relative z-10 flex flex-col items-center gap-0.5 rounded-full py-1.5 text-[11px] font-semibold transition-colors duration-300 text-white" href="/"><svg xmlns="http://www.w3.org/2000/svg" width="21" height="21" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-house lucide-home" aria-hidden="true"><path d="M15 21v-8a1 1 0 0 0-1-1h-4a1 1 0 0 0-1 1v8"></path><path d="M3 10a2 2 0 0 1 .709-1.528l7-6a2 2 0 0 1 2.582 0l7 6A2 2 0 0 1 21 10v9a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z"></path></svg>Accueil</a><a data-active="false" class="relative z-10 flex flex-col items-center gap-0.5 rounded-full py-1.5 text-[11px] font-semibold transition-colors duration-300 text-muted" href="/apps"><svg xmlns="http://www.w3.org/2000/svg" width="21" height="21" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-layout-grid" aria-hidden="true"><rect width="7" height="7" x="3" y="3" rx="1"></rect><rect width="7" height="7" x="14" y="3" rx="1"></rect><rect width="7" height="7" x="14" y="14" rx="1"></rect><rect width="7" height="7" x="3" y="14" rx="1"></rect></svg>Apps</a><a data-active="false" class="relative z-10 flex flex-col items-center gap-0.5 rounded-full py-1.5 text-[11px] font-semibold transition-colors duration-300 text-muted" href="/scan"><span class="-my-1 flex size-10 items-center justify-center rounded-full bg-fg text-bg shadow-lg"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-scan-line" aria-hidden="true"><path d="M3 7V5a2 2 0 0 1 2-2h2"></path><path d="M17 3h2a2 2 0 0 1 2 2v2"></path><path d="M21 17v2a2 2 0 0 1-2 2h-2"></path><path d="M7 21H5a2 2 0 0 1-2-2v-2"></path><path d="M7 12h10"></path></svg></span></a><a data-active="false" data-dock-custom="1" class="relative z-10 flex flex-col items-center gap-0.5 rounded-full py-1.5 text-[11px] font-semibold transition-colors duration-300 text-muted" href="/ventes"><svg xmlns="http://www.w3.org/2000/svg" width="21" height="21" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-receipt" aria-hidden="true"><path d="M12 17V7"></path><path d="M16 8h-6a2 2 0 0 0 0 4h4a2 2 0 0 1 0 4H8"></path><path d="M4 3a1 1 0 0 1 1-1 1.3 1.3 0 0 1 .7.2l.933.6a1.3 1.3 0 0 0 1.4 0l.934-.6a1.3 1.3 0 0 1 1.4 0l.933.6a1.3 1.3 0 0 0 1.4 0l.933-.6a1.3 1.3 0 0 1 1.4 0l.934.6a1.3 1.3 0 0 0 1.4 0l.933-.6A1.3 1.3 0 0 1 19 2a1 1 0 0 1 1 1v18a1 1 0 0 1-1 1 1.3 1.3 0 0 1-.7-.2l-.933-.6a1.3 1.3 0 0 0-1.4 0l-.934.6a1.3 1.3 0 0 1-1.4 0l-.933-.6a1.3 1.3 0 0 0-1.4 0l-.933.6a1.3 1.3 0 0 1-1.4 0l-.934-.6a1.3 1.3 0 0 0-1.4 0l-.933.6a1.3 1.3 0 0 1-.7.2 1 1 0 0 1-1-1z"></path></svg>Ventes</a><button class="relative z-10 flex flex-col items-center gap-0.5 rounded-full py-1.5 text-[11px] font-semibold text-muted"><svg xmlns="http://www.w3.org/2000/svg" width="21" height="21" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-menu" aria-hidden="true"><path d="M4 5h16"></path><path d="M4 12h16"></path><path d="M4 19h16"></path></svg>Menu</button></div></nav><main class="px-4 pt-[calc(0.5rem+var(--banner-h,0px))] pb-32 md:ml-[272px] md:px-8 md:pt-[calc(2rem+var(--banner-h,0px))] md:pb-12 print:m-0 print:p-0"><!--$--><!--/$--><div class="no-print mx-auto mb-3 flex max-w-6xl justify-end"><button type="button" class="solid-surface rounded-full border border-line px-3 py-1.5 text-xs font-semibold shadow-sm" data-demo-ai-badge="true">Essai IA Démo : 5 / 5 tests restants</button></div><div class="mx-auto max-w-6xl"><div class="page-enter"><!--$--><div class="mb-5 flex flex-wrap items-end justify-between gap-3"><div><div class="flex flex-wrap items-center gap-2"><p class="text-sm font-semibold text-muted first-letter:uppercase" translate="no" data-today="true">jeudi 17 décembre 2026</p><label class="inline-flex items-center rounded-full bg-volt-soft px-1 text-sm font-bold"><span class="sr-only">Exercice</span><select class="cursor-pointer rounded-full bg-transparent py-1 ps-2 pe-1 outline-none focus-visible:ring-2 focus-visible:ring-volt" data-year-picker="true"><option value="2026" selected="">Exercice 2026</option></select></label></div><h1 class="mt-1 text-[32px] leading-[1.05] font-bold tracking-[-0.035em] md:text-[40px]">Bonjour <!-- -->Visiteur<!-- -->,<br><span class="text-[var(--faint)]">voici votre journée.</span></h1></div><div class="flex flex-wrap gap-2"><a class="btn-ghost md:hidden" href="/scan"><svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-scan-line" aria-hidden="true"><path d="M3 7V5a2 2 0 0 1 2-2h2"></path><path d="M17 3h2a2 2 0 0 1 2 2v2"></path><path d="M21 17v2a2 2 0 0 1-2 2h-2"></path><path d="M7 21H5a2 2 0 0 1-2-2v-2"></path><path d="M7 12h10"></path></svg> Scanner</a><a class="btn-ghost" href="/produits/nouveau?photo=1"><svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-camera" aria-hidden="true"><path d="M13.997 4a2 2 0 0 1 1.76 1.05l.486.9A2 2 0 0 0 18.003 7H20a2 2 0 0 1 2 2v9a2 2 0 0 1-2 2H4a2 2 0 0 1-2-2V9a2 2 0 0 1 2-2h1.997a2 2 0 0 0 1.759-1.048l.489-.904A2 2 0 0 1 10.004 4z"></path><circle cx="12" cy="13" r="3"></circle></svg> Photo → produit</a><a class="btn-primary" href="/ventes/nouveau?k=facture"><svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-plus" aria-hidden="true"><path d="M5 12h14"></path><path d="M12 5v14"></path></svg> Facture</a></div></div><div class="stagger mb-5 grid grid-cols-2 gap-3 lg:grid-cols-4"><a class="block h-full" href="/ventes/ca"><div class="card h-full p-4 lift"><div class="flex items-center gap-2.5"><span class="flex size-9 shrink-0 items-center justify-center rounded-[12px] bg-volt-soft text-volt"><svg xmlns="http://www.w3.org/2000/svg" width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-trending-up" aria-hidden="true"><path d="M16 7h6v6"></path><path d="m22 7-8.5 8.5-5-5L2 17"></path></svg></span><span class="text-xs leading-tight font-semibold text-muted">CA du mois</span></div><div class="mt-3 text-[22px] leading-tight font-bold tracking-[-0.02em] md:text-[26px]"><span class="tabular-nums">44.040,00 MAD</span></div><div class="mt-1 text-xs font-medium text-muted">3 facture(s) / bon(s) livré(s)</div></div></a><div class="card h-full p-4 "><div class="flex items-center gap-2.5"><span class="flex size-9 shrink-0 items-center justify-center rounded-[12px] bg-volt-soft text-volt"><svg xmlns="http://www.w3.org/2000/svg" width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-hand-coins" aria-hidden="true"><path d="M11 15h2a2 2 0 1 0 0-4h-3c-.6 0-1.1.2-1.4.6L3 17"></path><path d="m7 21 1.6-1.4c.3-.4.8-.6 1.4-.6h4c1.1 0 2.1-.4 2.8-1.2l4.6-4.4a2 2 0 0 0-2.75-2.91l-4.2 3.9"></path><path d="m2 16 6 6"></path><circle cx="16" cy="9" r="2.9"></circle><circle cx="6" cy="5" r="3"></circle></svg></span><span class="text-xs leading-tight font-semibold text-muted">Encaissé ce mois</span></div><div class="mt-3 text-[22px] leading-tight font-bold tracking-[-0.02em] md:text-[26px]"><span class="tabular-nums">41.400,00 MAD</span></div></div><a class="block h-full" href="/ventes/creances"><div class="card h-full p-4 lift"><div class="flex items-center gap-2.5"><span class="flex size-9 shrink-0 items-center justify-center rounded-[12px] bg-volt-soft text-volt"><svg xmlns="http://www.w3.org/2000/svg" width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-receipt" aria-hidden="true"><path d="M12 17V7"></path><path d="M16 8h-6a2 2 0 0 0 0 4h4a2 2 0 0 1 0 4H8"></path><path d="M4 3a1 1 0 0 1 1-1 1.3 1.3 0 0 1 .7.2l.933.6a1.3 1.3 0 0 0 1.4 0l.934-.6a1.3 1.3 0 0 1 1.4 0l.933.6a1.3 1.3 0 0 0 1.4 0l.933-.6a1.3 1.3 0 0 1 1.4 0l.934.6a1.3 1.3 0 0 0 1.4 0l.933-.6A1.3 1.3 0 0 1 19 2a1 1 0 0 1 1 1v18a1 1 0 0 1-1 1 1.3 1.3 0 0 1-.7-.2l-.933-.6a1.3 1.3 0 0 0-1.4 0l-.934.6a1.3 1.3 0 0 1-1.4 0l-.933-.6a1.3 1.3 0 0 0-1.4 0l-.933.6a1.3 1.3 0 0 1-1.4 0l-.934-.6a1.3 1.3 0 0 0-1.4 0l-.933.6a1.3 1.3 0 0 1-.7.2 1 1 0 0 1-1-1z"></path></svg></span><span class="text-xs leading-tight font-semibold text-muted">Créances clients</span></div><div class="mt-3 text-[22px] leading-tight font-bold tracking-[-0.02em] md:text-[26px]"><span class="tabular-nums">10.440,00 MAD</span></div><div class="mt-1 text-xs font-medium text-muted">2 facture(s) / BL à encaisser</div></div></a><a class="block h-full" href="/stock"><div class="card h-full p-4 lift"><div class="flex items-center gap-2.5"><span class="flex size-9 shrink-0 items-center justify-center rounded-[12px] bg-volt-soft text-volt"><svg xmlns="http://www.w3.org/2000/svg" width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-boxes" aria-hidden="true"><path d="M2.97 12.92A2 2 0 0 0 2 14.63v3.24a2 2 0 0 0 .97 1.71l3 1.8a2 2 0 0 0 2.06 0L12 19v-5.5l-5-3-4.03 2.42Z"></path><path d="m7 16.5-4.74-2.85"></path><path d="m7 16.5 5-3"></path><path d="M7 16.5v5.17"></path><path d="M12 13.5V19l3.97 2.38a2 2 0 0 0 2.06 0l3-1.8a2 2 0 0 0 .97-1.71v-3.24a2 2 0 0 0-.97-1.71L17 10.5l-5 3Z"></path><path d="m17 16.5-5-3"></path><path d="m17 16.5 4.74-2.85"></path><path d="M17 16.5v5.17"></path><path d="M7.97 4.42A2 2 0 0 0 7 6.13v4.37l5 3 5-3V6.13a2 2 0 0 0-.97-1.71l-3-1.8a2 2 0 0 0-2.06 0l-3 1.8Z"></path><path d="M12 8 7.26 5.15"></path><path d="m12 8 4.74-2.85"></path><path d="M12 13.5V8"></path></svg></span><span class="text-xs leading-tight font-semibold text-muted">Valeur du stock</span></div><div class="mt-3 text-[22px] leading-tight font-bold tracking-[-0.02em] md:text-[26px]"><span class="tabular-nums">470.316,00 MAD</span></div><div class="mt-1 text-xs font-medium text-muted">29 article(s)</div></div></a></div><div class="stagger grid grid-cols-1 gap-5 lg:grid-cols-3"><section class="card min-w-0 lg:col-span-2"><div class="flex items-center justify-between gap-2 px-5 pt-4 pb-1"><h2 class="text-[15px] font-bold tracking-[-0.01em]">Chiffre d’affaires 2026</h2></div><div class="p-5 pt-3"><div data-year-chart="true"><div class="mb-2 flex flex-wrap items-center justify-between gap-2 text-xs"><span class="flex items-center gap-3 text-muted"><span class="flex items-center gap-1"><i class="size-2.5 rounded-sm" style="background:#10B981"></i> <span>En hausse</span></span><span class="flex items-center gap-1"><i class="size-2.5 rounded-sm" style="background:#EF4444"></i> <span>En baisse</span></span></span><span class="flex items-center gap-1.5"><b class="rounded-full px-2 py-0.5 tabular-nums" style="color:#94A3B8;background:#10B98122" translate="no" data-year-change="true">▲ —</b><span class="text-muted">Aucune vente le mois précédent</span></span></div><svg width="100%" height="190" role="img" aria-label="Chiffre d’affaires mois par mois" translate="no" direction="ltr"><line x1="0" y1="168" x2="100%" y2="168" stroke="currentColor" stroke-opacity="0.15"></line><g data-month="1" data-trend="flat"><title>Jan : 0,00 MAD</title><rect x="0%" y="0" width="8.333333333333334%" height="168" fill="transparent"></rect><rect x="1.9%" y="166" width="4.533333333333334%" height="2" rx="4" fill="#94A3B8" fill-opacity="1"></rect><text x="4.166666666666667%" y="183" text-anchor="middle" font-size="10" fill="currentColor" fill-opacity="0.55">Jan</text></g><g data-month="2" data-trend="flat"><title>Fév : 0,00 MAD</title><rect x="8.333333333333334%" y="0" width="8.333333333333334%" height="168" fill="transparent"></rect><rect x="10.233333333333334%" y="166" width="4.533333333333334%" height="2" rx="4" fill="#94A3B8" fill-opacity="1"></rect><text x="12.5%" y="183" text-anchor="middle" font-size="10" fill="currentColor" fill-opacity="0.55">Fév</text></g><g data-month="3" data-trend="flat"><title>Mar : 0,00 MAD</title><rect x="16.666666666666668%" y="0" width="8.333333333333334%" height="168" fill="transparent"></rect><rect x="18.566666666666666%" y="166" width="4.533333333333334%" height="2" rx="4" fill="#94A3B8" fill-opacity="1"></rect><text x="20.833333333333336%" y="183" text-anchor="middle" font-size="10" fill="currentColor" fill-opacity="0.55">Mar</text></g><g data-month="4" data-trend="flat"><title>Avr : 0,00 MAD</title><rect x="25%" y="0" width="8.333333333333334%" height="168" fill="transparent"></rect><rect x="26.9%" y="166" width="4.533333333333334%" height="2" rx="4" fill="#94A3B8" fill-opacity="1"></rect><text x="29.166666666666668%" y="183" text-anchor="middle" font-size="10" fill="currentColor" fill-opacity="0.55">Avr</text></g><g data-month="5" data-trend="flat"><title>Mai : 0,00 MAD</title><rect x="33.333333333333336%" y="0" width="8.333333333333334%" height="168" fill="transparent"></rect><rect x="35.233333333333334%" y="166" width="4.533333333333334%" height="2" rx="4" fill="#94A3B8" fill-opacity="1"></rect><text x="37.5%" y="183" text-anchor="middle" font-size="10" fill="currentColor" fill-opacity="0.55">Mai</text></g><g data-month="6" data-trend="flat"><title>Jun : 0,00 MAD</title><rect x="41.666666666666664%" y="0" width="8.333333333333334%" height="168" fill="transparent"></rect><rect x="43.56666666666666%" y="166" width="4.533333333333334%" height="2" rx="4" fill="#94A3B8" fill-opacity="1"></rect><text x="45.83333333333333%" y="183" text-anchor="middle" font-size="10" fill="currentColor" fill-opacity="0.55">Jun</text></g><g data-month="7" data-trend="flat"><title>Jul : 0,00 MAD</title><rect x="50%" y="0" width="8.333333333333334%" height="168" fill="transparent"></rect><rect x="51.9%" y="166" width="4.533333333333334%" height="2" rx="4" fill="#94A3B8" fill-opacity="1"></rect><text x="54.166666666666664%" y="183" text-anchor="middle" font-size="10" fill="currentColor" fill-opacity="0.55">Jul</text></g><g data-month="8" data-trend="flat"><title>Aoû : 0,00 MAD</title><rect x="58.333333333333336%" y="0" width="8.333333333333334%" height="168" fill="transparent"></rect><rect x="60.233333333333334%" y="166" width="4.533333333333334%" height="2" rx="4" fill="#94A3B8" fill-opacity="1"></rect><text x="62.5%" y="183" text-anchor="middle" font-size="10" fill="currentColor" fill-opacity="0.55">Aoû</text></g><g data-month="9" data-trend="flat"><title>Sep : 0,00 MAD</title><rect x="66.66666666666667%" y="0" width="8.333333333333334%" height="168" fill="transparent"></rect><rect x="68.56666666666668%" y="166" width="4.533333333333334%" height="2" rx="4" fill="#94A3B8" fill-opacity="1"></rect><text x="70.83333333333334%" y="183" text-anchor="middle" font-size="10" fill="currentColor" fill-opacity="0.55">Sep</text></g><g data-month="10" data-trend="flat"><title>Oct : 0,00 MAD</title><rect x="75%" y="0" width="8.333333333333334%" height="168" fill="transparent"></rect><rect x="76.9%" y="166" width="4.533333333333334%" height="2" rx="4" fill="#94A3B8" fill-opacity="1"></rect><text x="79.16666666666667%" y="183" text-anchor="middle" font-size="10" fill="currentColor" fill-opacity="0.55">Oct</text></g><g data-month="11" data-trend="flat"><title>Nov : 0,00 MAD</title><rect x="83.33333333333333%" y="0" width="8.333333333333334%" height="168" fill="transparent"></rect><rect x="85.23333333333333%" y="166" width="4.533333333333334%" height="2" rx="4" fill="#94A3B8" fill-opacity="1"></rect><text x="87.5%" y="183" text-anchor="middle" font-size="10" fill="currentColor" fill-opacity="0.55">Nov</text></g><g data-month="12" data-trend="up"><title>Déc : 44.040,00 MAD</title><rect x="91.66666666666667%" y="0" width="8.333333333333334%" height="168" fill="transparent"></rect><rect x="93.56666666666668%" y="30" width="4.533333333333334%" height="138" rx="4" fill="#10B981" fill-opacity="1"></rect><text x="95.83333333333334%" y="24" text-anchor="middle" font-size="10" font-weight="600" fill="currentColor" fill-opacity="0.65">44k</text><text x="95.83333333333334%" y="183" text-anchor="middle" font-size="10" fill="currentColor" fill-opacity="0.55">Déc</text></g></svg></div></div></section><section class="card min-w-0 "><div class="flex items-center justify-between gap-2 px-5 pt-4 pb-1"><h2 class="text-[15px] font-bold tracking-[-0.01em]">État des encaissements</h2></div><div class="p-5 pt-3"><div data-cash-donut="true"><svg viewBox="0 0 42 42" class="mx-auto block size-40" role="img" aria-label="État des encaissements" translate="no" direction="ltr"><circle cx="21" cy="21" r="15.915" fill="none" stroke="currentColor" stroke-opacity="0.1" stroke-width="5"></circle><circle cx="21" cy="21" r="15.915" fill="none" stroke="#10B981" stroke-width="5" stroke-dasharray="79.06111111111112 20.938888888888883" stroke-dashoffset="25" data-part="paid"></circle><circle cx="21" cy="21" r="15.915" fill="none" stroke="#F59E0B" stroke-width="5" stroke-dasharray="19.33888888888889 80.66111111111111" stroke-dashoffset="-54.861111111111114" data-part="waiting"></circle><text x="21" y="22" text-anchor="middle" font-size="7" font-weight="700" fill="currentColor">80%</text></svg><ul class="mt-3 space-y-1.5 text-sm"><li class="flex items-center justify-between gap-2" data-legend="paid"><span class="flex items-center gap-2"><i class="size-2.5 shrink-0 rounded-full" style="background:#10B981"></i> <span>Encaissés</span></span><b class="tabular-nums" translate="no">41.400,00 MAD</b></li><li class="flex items-center justify-between gap-2" data-legend="waiting"><span class="flex items-center gap-2"><i class="size-2.5 shrink-0 rounded-full" style="background:#F59E0B"></i> <span>En attente</span></span><b class="tabular-nums" translate="no">10.440,00 MAD</b></li><li class="flex items-center justify-between gap-2" data-legend="late"><span class="flex items-center gap-2"><i class="size-2.5 shrink-0 rounded-full" style="background:#EF4444"></i> <span>En retard</span></span><b class="tabular-nums" translate="no">0,00 MAD</b></li></ul></div></div></section><section class="card min-w-0 "><div class="flex items-center justify-between gap-2 px-5 pt-4 pb-1"><h2 class="text-[15px] font-bold tracking-[-0.01em]">Alertes stock</h2><a class="text-xs text-volt" href="/stock?tab=mouvements">Voir →</a></div><div class="p-5 pt-3"><ul class="-my-1 divide-y divide-line text-sm"><li class="flex justify-between gap-2 py-1.5"><a class="truncate hover:text-volt" href="/produits/15"><svg xmlns="http://www.w3.org/2000/svg" width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-triangle-exclamation-point lucide-alert-triangle lucide-triangle-alert mr-1 inline text-amber-500" aria-hidden="true"><path d="m21.73 18-8-14a2 2 0 0 0-3.48 0l-8 14A2 2 0 0 0 4 21h16a2 2 0 0 0 1.73-3"></path><path d="M12 9v4"></path><path d="M12 17h.01"></path></svg>Gaz R32 – bouteille 10 kg</a><span class="shrink-0 tabular-nums text-muted">2<!-- --> <!-- -->U</span></li></ul></div></section><section class="card min-w-0 lg:col-span-2"><div class="flex items-center justify-between gap-2 px-5 pt-4 pb-1"><h2 class="text-[15px] font-bold tracking-[-0.01em]">Derniers documents</h2></div><div class="p-5 pt-3"><ul class="-my-1 divide-y divide-line text-sm"><li><a class="flex items-center justify-between gap-2 py-1.5 hover:text-volt" href="/achats/15"><span class="min-w-0 truncate"><b>RET-2026-0002</b> <span class="text-muted">· <!-- -->Bon de retour fournisseur<!-- --> · <!-- -->Électro Distribution Sud<!-- --> · <!-- -->15/12/2026</span></span><span class="flex shrink-0 items-center gap-2"><span class="hidden tabular-nums sm:inline">7.800,00 MAD</span><span class="inline-flex items-center gap-1.5 rounded-full px-2.5 py-1 text-[11px] leading-none font-semibold whitespace-nowrap bg-volt-soft text-volt"><i class="size-1.5 rounded-full bg-volt"></i>Validé</span></span></a></li><li><a class="flex items-center justify-between gap-2 py-1.5 hover:text-volt" href="/achats/14"><span class="min-w-0 truncate"><b>BR-2026-0001</b> <span class="text-muted">· <!-- -->Bon de réception<!-- --> · <!-- -->Électro Distribution Sud<!-- --> · <!-- -->14/12/2026</span></span><span class="flex shrink-0 items-center gap-2"><span class="hidden tabular-nums sm:inline">7.800,00 MAD</span><span class="inline-flex items-center gap-1.5 rounded-full px-2.5 py-1 text-[11px] leading-none font-semibold whitespace-nowrap bg-emerald-500/12 text-emerald-700 dark:text-emerald-300"><i class="size-1.5 rounded-full bg-emerald-500"></i>Reçu</span></span></a></li><li><a class="flex items-center justify-between gap-2 py-1.5 hover:text-volt" href="/achats/13"><span class="min-w-0 truncate"><b>BC-2/2026</b> <span class="text-muted">· <!-- -->Bon de commande<!-- --> · <!-- -->Électro Distribution Sud<!-- --> · <!-- -->07/12/2026</span></span><span class="flex shrink-0 items-center gap-2"><span class="hidden tabular-nums sm:inline">41.400,00 MAD</span><span class="inline-flex items-center gap-1.5 rounded-full px-2.5 py-1 text-[11px] leading-none font-semibold whitespace-nowrap bg-volt-soft text-volt"><i class="size-1.5 rounded-full bg-volt"></i>Envoyé</span></span></a></li><li><a class="flex items-center justify-between gap-2 py-1.5 hover:text-volt" href="/achats/12"><span class="min-w-0 truncate"><b>BC-1/2026</b> <span class="text-muted">· <!-- -->Bon de commande<!-- --> · <!-- -->Électro Distribution Sud<!-- --> · <!-- -->13/12/2026</span></span><span class="flex shrink-0 items-center gap-2"><span class="hidden tabular-nums sm:inline">7.800,00 MAD</span><span class="inline-flex items-center gap-1.5 rounded-full px-2.5 py-1 text-[11px] leading-none font-semibold whitespace-nowrap bg-volt-soft text-volt"><i class="size-1.5 rounded-full bg-volt"></i>Envoyé</span></span></a></li><li><a class="flex items-center justify-between gap-2 py-1.5 hover:text-volt" href="/achats/11"><span class="min-w-0 truncate"><b>DP-2026-0001</b> <span class="text-muted">· <!-- -->Demande de prix<!-- --> · <!-- -->Électro Distribution Sud<!-- --> · <!-- -->12/12/2026</span></span><span class="flex shrink-0 items-center gap-2"><span class="hidden tabular-nums sm:inline">7.800,00 MAD</span><span class="inline-flex items-center gap-1.5 rounded-full px-2.5 py-1 text-[11px] leading-none font-semibold whitespace-nowrap bg-volt-soft text-volt"><i class="size-1.5 rounded-full bg-volt"></i>Envoyé</span></span></a></li><li><a class="flex items-center justify-between gap-2 py-1.5 hover:text-volt" href="/ventes/10"><span class="min-w-0 truncate"><b>RET-2026-0001</b> <span class="text-muted">· <!-- -->Bon de retour client<!-- --> · <!-- -->Clinique Al Amal<!-- --> · <!-- -->11/12/2026</span></span><span class="flex shrink-0 items-center gap-2"><span class="hidden tabular-nums sm:inline">7.800,00 MAD</span><span class="inline-flex items-center gap-1.5 rounded-full px-2.5 py-1 text-[11px] leading-none font-semibold whitespace-nowrap bg-volt-soft text-volt"><i class="size-1.5 rounded-full bg-volt"></i>Validé</span></span></a></li><li><a class="flex items-center justify-between gap-2 py-1.5 hover:text-volt" href="/ventes/9"><span class="min-w-0 truncate"><b>AV-1/2026</b> <span class="text-muted">· <!-- -->Avoir<!-- --> · <!-- -->Clinique Al Amal<!-- --> · <!-- -->10/12/2026</span></span><span class="flex shrink-0 items-center gap-2"><span class="hidden tabular-nums sm:inline">7.800,00 MAD</span><span class="inline-flex items-center gap-1.5 rounded-full px-2.5 py-1 text-[11px] leading-none font-semibold whitespace-nowrap bg-volt-soft text-volt"><i class="size-1.5 rounded-full bg-volt"></i>Validé</span></span></a></li><li><a class="flex items-center justify-between gap-2 py-1.5 hover:text-volt" href="/ventes/8"><span class="min-w-0 truncate"><b>BL-2/2026</b> <span class="text-muted">· <!-- -->Bon de livraison<!-- --> · <!-- -->Ferme Tafilalet Agri<!-- --> · <!-- -->06/12/2026</span></span><span class="flex shrink-0 items-center gap-2"><span class="hidden tabular-nums sm:inline">41.400,00 MAD</span><span class="inline-flex items-center gap-1.5 rounded-full px-2.5 py-1 text-[11px] leading-none font-semibold whitespace-nowrap bg-emerald-500/12 text-emerald-700 dark:text-emerald-300"><i class="size-1.5 rounded-full bg-emerald-500"></i>Livré</span></span></a></li></ul></div></section><section class="card min-w-0 "><div class="flex items-center justify-between gap-2 px-5 pt-4 pb-1"><h2 class="text-[15px] font-bold tracking-[-0.01em]">Top produits · 90 jours</h2></div><div class="p-5 pt-3"><ul class="-my-1 divide-y divide-line text-sm"><li class="flex justify-between gap-2 py-1.5"><span class="truncate">Pompe solaire 3 CV — fourniture et installation</span><span class="shrink-0 tabular-nums text-muted">34.500,00 MAD</span></li><li class="flex justify-between gap-2 py-1.5"><span class="truncate">Prestation</span><span class="shrink-0 tabular-nums text-muted">5.000,00 MAD</span></li><li class="flex justify-between gap-2 py-1.5"><span class="truncate">Main d’œuvre et mise en service</span><span class="shrink-0 tabular-nums text-muted">2.500,00 MAD</span></li><li class="flex justify-between gap-2 py-1.5"><span class="truncate">Déplacement et pose</span><span class="shrink-0 tabular-nums text-muted">1.200,00 MAD</span></li></ul></div></section></div><!--$--><!--/$--><!--/$--></div><dialog class="fixed inset-0 m-auto h-fit w-[min(420px,calc(100vw-2rem))] rounded-3xl border border-line bg-white p-0 text-fg shadow-2xl backdrop:bg-black/50 dark:bg-slate-900" data-demo-modal="true"><form class="space-y-3 p-6"><div class="flex items-start justify-between gap-3"><h2 class="text-lg leading-snug font-extrabold">Vous aimez l’interface ? Testez ManageSARL gratuitement pour votre société</h2><button type="button" class="rounded-full p-1.5 hover:bg-sunken" aria-label="Fermer"><svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-x" aria-hidden="true"><path d="M18 6 6 18"></path><path d="m6 6 12 12"></path></svg></button></div><label class="block"><span class="label">Nom / Entreprise</span><input class="input" autocomplete="name" maxlength="80" placeholder="Votre nom ou votre société" required="" value=""></label><label class="block"><span class="label">Numéro WhatsApp</span><input class="input" type="tel" inputmode="tel" dir="ltr" autocomplete="tel" maxlength="30" placeholder="06 12 34 56 78" required="" value=""></label><input type="text" tabindex="-1" autocomplete="off" aria-hidden="true" class="absolute -left-[9999px] size-px opacity-0" value=""><button type="submit" class="btn-primary w-full justify-center"><svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-arrow-right" aria-hidden="true"><path d="M5 12h14"></path><path d="m12 5 7 7-7 7"></path></svg> Continuer la démo</button><p class="text-center text-[11px] text-muted">Utilisés uniquement pour vous recontacter au sujet de ManageSARL.</p><button type="button" class="block w-full text-center text-xs font-semibold text-muted underline underline-offset-4 hover:text-fg" data-demo-skip="true">Continuer sans renseigner</button></form></dialog></div></main></div><script nonce="">requestAnimationFrame(function(){$RT=performance.now()});</script><script nonce="" id="_R_">(globalThis["TURBOPACK"] || (globalThis["TURBOPACK"] = [])).push({"otherChunks":["static/chunks/310vm2bl3xxpt.js","static/chunks/0u52r497rfyar.js","static/chunks/135ch7k38v3rr.js","static/chunks/3fosoh-pxeu6t.js"],"runtimeModuleIds":[94553]});</script><script src="/_next/static/chunks/310vm2bl3xxpt.js" nonce="" async=""></script><script nonce="">$RB=[];$RV=function(a){$RT=performance.now();for(var b=0;b<a.length;b+=2){var c=a[b],e=a[b+1];null!==e.parentNode&&e.parentNode.removeChild(e);var f=c.parentNode;if(f){var g=c.previousSibling,h=0;do{if(c&&8===c.nodeType){var d=c.data;if("/$"===d||"/&"===d)if(0===h)break;else h--;else"$"!==d&&"$?"!==d&&"$~"!==d&&"$!"!==d&&"&"!==d||h++}d=c.nextSibling;f.removeChild(c);c=d}while(c);for(;e.firstChild;)f.insertBefore(e.firstChild,c);g.data="$";g._reactRetry&&requestAnimationFrame(g._reactRetry)}}a.length=0};
$RC=function(a,b){if(b=document.getElementById(b))(a=document.getElementById(a))?(a.previousSibling.data="$~",$RB.push(a,b),2===$RB.length&&("number"!==typeof $RT?requestAnimationFrame($RV.bind(null,$RB)):(a=performance.now(),setTimeout($RV.bind(null,$RB),2300>a&&2E3<a?2300-a:$RT+300-a)))):b.parentNode.removeChild(b)};$RC("B:0","S:0")</script><script nonce="">$RC("B:1","S:1")</script><script nonce="">(self.__next_f=self.__next_f||[]).push([0])</script><script nonce="">self.__next_f.push([1,"1:\"$Sreact.fragment\"\n4:\"/_next/static/chunks/100bmt-ehf97i.js\"\n5:\"LoadingBoundaryProvider\"\n6:I[39756,[\"$4\"],\"$5\"]\na:I[97367,[\"$4\"],\"OutletBoundary\"]\nb:\"$Sreact.suspense\"\nd:\"ViewportBoundary\"\ne:I[97367,[\"$4\"],\"$d\"]\n10:\"MetadataBoundary\"\n11:I[97367,[\"$4\"],\"$10\"]\n13:I[68027,[\"$4\"],\"default\",1]\n:HL[\"/_next/static/chunks/0put1125alx5m.css\",\"style\",{\"nonce\":\"ZmQ0Y2ZiZGEtZGNlOS00MjM4LWEyNzItMjQwMDhmN2Q2OWM3\"}]\n:HL[\"/_next/static/chunks/2vpormuop2qnv.css\",\"style\",{\"nonce\":\"ZmQ0Y2ZiZGEtZGNlOS00MjM4LWEyNzItMjQwMDhmN2Q2OWM3\"}]\n:HL[\"/_next/static/media/53897e768d329f66-s.p.3t6q91iet4nsy.woff2\",\"font\",{\"crossOrigin\":\"\",\"nonce\":\"ZmQ0Y2ZiZGEtZGNlOS00MjM4LWEyNzItMjQwMDhmN2Q2OWM3\",\"type\":\"font/woff2\"}]\n:HL[\"/_next/static/media/d8aeca813a9ab546-s.p.18rizl4rsrl42.woff2\",\"font\",{\"crossOrigin\":\"\",\"nonce\":\"ZmQ0Y2ZiZGEtZGNlOS00MjM4LWEyNzItMjQwMDhmN2Q2OWM3\",\"type\":\"font/woff2\"}]\n8:[[\"children\",{\"s\":\"__PAGE__\",\"d\":{\"r\":[\"$\",\"$1\",\"c\",{\"children\":[\"$L9\",[[\"$\",\"script\",\"script-0\",{\"src\":\"/_next/static/chunks/30l7-70lyt-zj.js\",\"async\":true,\"nonce\":\"ZmQ0Y2ZiZGEtZGNlOS00MjM4LWEyNzItMjQwMDhmN2Q2OWM3\"}]],[\"$\",\"$La\",null,{\"children\":[\"$\",\"$b\",null,{\"name\":\"Next.MetadataOutlet\",\"children\":\"$@c\"}]}]]}],\"p\":false,\"v\":null}}]]\n3:[[\"children\",{\"s\":\"(app)\",\"h\":4,\"d\":{\"r\":[\"$\",\"$L6\",null,{\"loading\":[[\"$\",\"div\",\"l\",{\"aria-busy\":\"true\",\"aria-label\":\"Chargement\",\"className\":\"animate-pulse space-y-5\",\"children\":[[\"$\",\"div\",null,{\"className\":\"h-9 w-56 rounded-xl bg-sunken\"}],[\"$\",\"div\",null,{\"className\":\"grid grid-cols-2 gap-3 lg:grid-cols-4\",\"children\":[[\"$\",\"div\",\"0\",{\"className\":\"h-24 rounded-2xl bg-sunken\"}],[\"$\",\"div\",\"1\",{\"className\":\"h-24 rounded-2xl bg-sunken\"}],[\"$\",\"div\",\"2\",{\"className\":\"h-24 rounded-2xl bg-sunken\"}],[\"$\",\"div\",\"3\",{\"className\":\"h-24 rounded-2xl bg-sunken\"}]]}],[\"$\",\"div\",null,{\"className\":\"h-64 rounded-2xl bg-sunken\"}]]}],[],null],\"children\":[\"$\",\"$1\",\"c\",{\"children\":[[[\"$\",\"script\",\"script-0\",{\"src\":\"/_next/static/chunks/3kcyuikv8lvz3.js\",\"async\":true,\"nonce\":\"ZmQ0Y2ZiZGEtZGNlOS00MjM4LWEyNzItMjQwMDhmN2Q2OWM3\"}],[\"$\",\"script\",\"script-1\",{\"src\":\"/_next/static/chunks/3j--zgdrxq0f8.js\",\"async\":true,\"nonce\":\"ZmQ0Y2ZiZGEtZGNlOS00MjM4LWEyNzItMjQwMDhmN2Q2OWM3\"}],[\"$\",\"script\",\"script-2\",{\"src\":\"/_next/static/chunks/06z3oo8_pmp62.js\",\"async\":true,\"nonce\":\"ZmQ0Y2ZiZGEtZGNlOS00MjM4LWEyNzItMjQwMDhmN2Q2OWM3\"}]],\"$L7\"]}]}],\"p\":false,\"v\":null},\"c\":\"$Q8\"}]]\n0:{\"P\":null,\"c\":[\"\",\"?entree=1\"],\"q\":\"?entree=1\",\"i\":false,\"t\":{\"t\":{\"s\":\"\",\"h\":24,\"d\":{\"r\":[\"$\",\"$1\",\"c\",{\"children\":[[[\"$\",\"link\",\"0\",{\"rel\":\"stylesheet\",\"href\":\"/_next/static/chunks/0put1125alx5m.css\",\"precedence\":\"next\",\"crossOrigin\":\"$undefined\",\"nonce\":\"ZmQ0Y2ZiZGEtZGNlOS00MjM4LWEyNzItMjQwMDhmN2Q2OWM3\"}],[\"$\",\"link\",\"1\",{\"rel\":\"stylesheet\",\"href\":\"/_next/static/chunks/2vpormuop2qnv.css\",\"precedence\":\"next\",\"crossOrigin\":\"$undefined\",\"nonce\":\"ZmQ0Y2ZiZGEtZGNlOS00MjM4LWEyNzItMjQwMDhmN2Q2OWM3\"}],[\"$\",\"script\",\"script-0\",{\"src\":\"/_next/static/chunks/100bmt-ehf97i.js\",\"async\":true,\"nonce\":\"ZmQ0Y2ZiZGEtZGNlOS00MjM4LWEyNzItMjQwMDhmN2Q2OWM3\"}]],\"$L2\"]}],\"p\":false,\"v\":null},\"c\":\"$Q3\"},\"h\":{\"r\":[\"$\",\"$1\",\"h\",{\"children\":[null,[\"$\",\"$Le\",null,{\"children\":\"$Lf\"}],[\"$\",\"$L11\",null,{\"children\":[[\"$\",\"div\",null,{\"hidden\":true,\"children\":[\"$\",\"$b\",null,{\"name\":\"Next.Metadata\",\"children\":\"$L12\"}]}],null]}],[\"$\",\"meta\",null,{\"name\":\"next-size-adjust\",\"content\":\"\"}]]}],\"p\":false,\"v\":null}},\"m\":\"$undefined\",\"G\":[\"$13\",[[\"$\",\"link\",\"0\",{\"rel\":\"stylesheet\",\"href\":\"/_next/static/chunks/0put1125alx5m.css\",\"precedence\":\"next\",\"crossOrigin\":\"$undefined\",\"nonce\":\"ZmQ0Y2ZiZGEtZGNlOS00MjM4LWEyNzItMjQwMDhmN2Q2OWM3\"}],[\"$\",\"link\",\"1\",{\"rel\":\"stylesheet\",\"href\":\"/_next/static/chunks/2vpormuop2qnv.css\",\"precedence\":\"next\",\"crossOrigin\":\"$undefined\",\"nonce\":\"ZmQ0Y2ZiZGEtZGNlOS00MjM4LWEyNzItMjQwMDhmN2Q2OWM3\"}]]],\"S\":false,\"r\":\"$undefined\",\"s\":\"$undefined\",\"a\":\"$undefined\",\"l\":\"$undefined\",\"p\":\"$undefined\",\"d\":\"$undefined\",\"b\":\"Gru1wy5hpqF49bytbj4mR\"}\n14:I[66183,[\"$4\"],\"default\"]\n15:I[75442,[\"$4\"],\"default\"]\n16:I[22263,[\"$4\"],\"default\"]\n17:I[39756,[\"$4\"],\"default\"]\n18:\"/_next/static/chunks/3864f98sdnqe8.js\"\n19:I[52018,[\"$4\",\"$18\"],\"default\"]\n1a:I[37457,[\"$4\"],\"default\"]\n2:[\"$\",\"html\",null,{\"lang\":\"fr\",\"dir\":\"ltr\",\"className\":\"S_0dea_variable T9aC-a_variable\",\"style\":\"$undefined\",\"suppressHydrationWarning\":true,\"children\":[[\"$\",\"head\",null,{\"children\":[false,[\"$\",\"script\",null,{\"nonce\":\"ZmQ0Y2ZiZGEtZGNlOS00MjM4LWEyNzItMjQwMDhmN2Q2OWM3\",\"suppressHydrationWarning\":true,\"dangerouslySetInnerHTML\":{\"__html\":\"try{var t=localStorage.getItem('theme');if(t!=='dark'\u0026\u0026t!=='light')t=matchMedia('(prefers-color-scheme: dark)').matches?'dark':'light';document.documentElement.classList.add(t)}catch(e){}\"}}]]}],[\"$\",\"body\",null,{\"children\":[[\"$\",\"$L14\",null,{}],[\"$\",\"$L15\",null,{\"lang\":\"fr\"}],[\"$\",\"$L16\",null,{\"lang\":\"fr\"}],[\"$\",\"div\",null,{\"className\":\"bg-blobs\",\"aria-hidden\":\"true\",\"children\":[[\"$\",\"i\",null,{}],[\"$\",\"i\",null,{}],[\"$\",\"i\",null,{}]]}],[\"$\",\"$L17\",null,{\"parallelRouterKey\":\"children\",\"error\":\"$19\",\"errorStyles\":[],\"errorScripts\":[[\"$\",\"script\",\"script-0\",{\"src\":\"/_next/static/chunks/3864f98sdnqe8.js\",\"async\":true,\"nonce\":\"ZmQ0Y2ZiZGEtZGNlOS00MjM4LWEyNzItMjQwMDhmN2Q2OWM3\"}]],\"template\":[\"$\",\"$L1a\",null,{}],\"templateStyles\":\"$undefined\",\"templateScripts\":\"$undefined\",\"notFound\":[[[\"$\",\"title\",null,{\"children\":\"404: This page could not be found.\"}],[\"$\",\"div\",null,{\"style\":{\"fontFamily\":\"system-ui,\\\"Segoe UI\\\",Roboto,Helvetica,Arial,sans-serif,\\\"Apple Color Emoji\\\",\\\"Segoe UI Emoji\\\"\",\"height\":\"100vh\",\"textAlign\":\"center\",\"display\":\"flex\",\"flexDirection\":\"column\",\"alignItems\":\"center\",\"justifyContent\":\"center\"},\"children\":[\"$\",\"div\",null,{\"children\":[[\"$\",\"style\",null,{\"dangerouslySetInnerHTML\":{\"__html\":\"body{color:#000;background:#fff;margin:0}.next-error-h1{border-right:1px solid rgba(0,0,0,.3)}@media (prefers-color-scheme:dark){body{color:#fff;background:#000}.next-error-h1{border-right:1px solid rgba(255,255,255,.3)}}\"}}],[\"$\",\"h1\",null,{\"className\":\"next-error-h1\",\"style\":{\"display\":\"inline-block\",\"margin\":\"0 20px 0 0\",\"padding\":\"0 23px 0 0\",\"fontSize\":24,\"fontWeight\":500,\"verticalAlign\":\"top\",\"lineHeight\":\"49px\"},\"children\":404}],[\"$\",\"div\",null,{\"style\":{\"display\":\"inline-block\"},\"children\":[\"$\",\"h2\",null,{\"style\":{\"fontSize\":14,\"fontWeight\":400,\"lineHeight\":\"49px\",\"margin\":0},\"children\":\"This page could not be found.\"}]}]]}]}]],[]],\"forbidden\":\"$undefined\",\"unauthorized\":\"$undefined\"}]]}]]}]\n1b:\"/_next/static/chunks/3kcyuikv8lvz3.js\"\n1c:\"/_next/static/chunks/3j--zgdrxq0f8.js\"\n1d:\"/_next/static/chunks/06z3oo8_pmp62.js\"\n1e:\"/_next/static/chunks/30l7-70lyt-zj.js\"\n1f:I[71694,[\"$4\",\"$1b\",\"$1c\",\"$1d\",\"$1e\"],\"default\"]\n20:I[22016,[\"$4\",\"$1b\",\"$1c\",\"$1d\",\"$1e\"],\"\"]\n21:I[5014,[\"$4\",\"$1b\",\"$1c\",\"$1d\",\"$1e\"],\"default\"]\n22:I[18846,[\"$4\",\"$1b\",\"$1c\",\"$1d\",\"$1e\"],\"CountUp\"]\n9:[null,false,[\"$\",\"div\",null,{\"className\":\"mb-5 flex flex-wrap items-end justify-between gap-3\",\"children\":[[\"$\",\"div\",null,{\"children\":[[\"$\",\"div\",null,{\"className\":\"flex flex-wrap items-center gap-2\",\"children\":[[\"$\",\"p\",null,{\"className\":\"text-sm font-semibold text-muted first-letter:uppercase\",\"translate\":\"no\",\"data-today\":true,\"children\":\"jeudi 17 décembre 2026\"}],[\"$\",\"$L1f\",null,{\"year\":2026,\"years\":[2026],\"current\":2026}]]}],[\"$\",\"h1\",null,{\"className\":\"mt-1 text-[32px] leading-[1.05] font-bold tracking-[-0.035em] md:text-[40px]\",\"children\":[\"Bonjour \",\"Visiteur\",\",\",[\"$\",\"br\",null,{}],[\"$\",\"span\",null,{\"className\":\"text-[var(--faint)]\",\"children\":\"voici votre journée.\"}]]}]]}],[\"$\",\"div\",null,{\"className\":\"flex flex-wrap gap-2\",\"children\":[[\"$\",\"$L20\",null,{\"href\":\"/scan\",\"className\":\"btn-ghost md:hidden\",\"children\":[[\"$\",\"$L21\",null,{\"ref\":\"$undefined\",\"icon\":{\"name\":\"scan-line\",\"size\":24,\"node\":[[\"path\",{\"d\":\"M3 7V5a2 2 0 0 1 2-2h2\",\"key\":\"aa7l1z\"}],[\"path\",{\"d\":\"M17 3h2a2 2 0 0 1 2 2v2\",\"key\":\"4qcy5o\"}],[\"path\",{\"d\":\"M21 17v2a2 2 0 0 1-2 2h-2\",\"key\":\"6vwrx8\"}],[\"path\",{\"d\":\"M7 21H5a2 2 0 0 1-2-2v-2\",\"key\":\"ioqczr\"}],[\"path\",{\"d\":\"M7 12h10\",\"key\":\"b7w52i\"}]]},\"className\":\"$undefined\",\"size\":16}],\" Scanner\"]}],[\"$\",\"$L20\",null,{\"href\":\"/produits/nouveau?photo=1\",\"className\":\"btn-ghost\",\"children\":[[\"$\",\"$L21\",null,{\"ref\":\"$undefined\",\"icon\":{\"name\":\"camera\",\"size\":24,\"node\":[[\"path\",{\"d\":\"M13.997 4a2 2 0 0 1 1.76 1.05l.486.9A2 2 0 0 0 18.003 7H20a2 2 0 0 1 2 2v9a2 2 0 0 1-2 2H4a2 2 0 0 1-2-2V9a2 2 0 0 1 2-2h1.997a2 2 0 0 0 1.759-1.048l.489-.904A2 2 0 0 1 10.004 4z\",\"key\":\"18u6gg\"}],[\"circle\",{\"cx\":\"12\",\"cy\":\"13\",\"r\":\"3\",\"key\":\"1vg3eu\"}]]},\"className\":\"$undefined\",\"size\":16}],\" Photo → produit\"]}],[\"$\",\"$L20\",null,{\"href\":\"/ventes/nouveau?k=facture\",\"className\":\"btn-primary\",\"children\":[[\"$\",\"$L21\",null,{\"ref\":\"$undefined\",\"icon\":{\"name\":\"plus\",\"size\":24,\"node\":[[\"path\",{\"d\":\"M5 12h14\",\"key\":\"1ays0h\"}],[\"path\",{\"d\":\"M12 5v14\",\"key\":\"s699le\"}]]},\"className\":\"$undefined\",\"size\":16}],\" Facture\"]}]]}]]}],false,\"$undefined\",false,[\"$\",\"div\",null,{\"className\":\"stagger mb-5 grid grid-cols-2 gap-3 lg:grid-cols-4\",\"children\":[[\"$\",\"$L20\",null,{\"href\":\"/ventes/ca\",\"className\":\"block h-full\",\"children\":[\"$\",\"div\",null,{\"className\":\"card h-full p-4 lift\",\"children\":[[\"$\",\"div\",null,{\"className\":\"flex items-center gap-2.5\",\"children\":[[\"$\",\"span\",null,{\"className\":\"flex size-9 shrink-0 items-center justify-center rounded-[12px] bg-volt-soft text-volt\",\"children\":[\"$\",\"$L21\",null,{\"ref\":\"$undefined\",\"icon\":{\"name\":\"trending-up\",\"size\":24,\"node\":[[\"path\",{\"d\":\"M16 7h6v6\",\"key\":\"box55l\"}],[\"path\",{\"d\":\"m22 7-8.5 8.5-5-5L2 17\",\"key\":\"1t1m79\"}]]},\"className\":\"$undefined\",\"size\":17}]}],[\"$\",\"span\",null,{\"className\":\"text-xs leading-tight font-semibold text-muted\",\"children\":\"CA du mois\"}]]}],[\"$\",\"div\",null,{\"className\":\"mt-3 text-[22px] leading-tight font-bold tracking-[-0.02em] md:text-[26px]\",\"children\":[\"$\",\"$L22\",null,{\"text\":\"44.040,00 MAD\"}]}],[\"$\",\"div\",null,{\"className\":\"mt-1 text-xs font-medium text-muted\",\"children\":\"3 facture(s) / bon(s) livré(s)\"}]]}]}],[\"$\",\"div\",null,{\"className\":\"card h-full p-4 \",\"children\":[[\"$\",\"div\",null,{\"className\":\"flex items-center gap-2.5\",\"children\":[[\"$\",\"span\",null,{\"className\":\"flex size-9 shrink-0 items-center justify-center rounded-[12px] bg-volt-soft text-volt\",\"children\":[\"$\",\"$L21\",null,{\"ref\":\"$undefined\",\"icon\":{\"name\":\"hand-coins\",\"size\":24,\"node\":[[\"path\",{\"d\":\"M11 15h2a2 2 0 1 0 0-4h-3c-.6 0-1.1.2-1.4.6L3 17\",\"key\":\"geh8rc\"}],[\"path\",{\"d\":\"m7 21 1.6-1.4c.3-.4.8-.6 1.4-.6h4c1.1 0 2.1-.4 2.8-1.2l4.6-4.4a2 2 0 0 0-2.75-2.91l-4.2 3.9\",\"key\":\"1fto5m\"}],[\"path\",{\"d\":\"m2 16 6 6\",\"key\":\"1pfhp9\"}],[\"circle\",{\"cx\":\"16\",\"cy\":\"9\",\"r\":\"2.9\",\"key\":\"1n0dlu\"}],[\"circle\",{\"cx\":\"6\",\"cy\":\"5\",\"r\":\"3\",\"key\":\"151irh\"}]]},\"className\":\"$undefined\",\"size\":17}]}],[\"$\",\"span\",null,{\"className\":\"text-xs leading-tight font-semibold text-muted\",\"children\":\"Encaissé ce mois\"}]]}],[\"$\",\"div\",null,{\"className\":\"mt-3 text-[22px] leading-tight font-bold tracking-[-0.02em] md:text-[26px]\",\"children\":[\"$\",\"$L22\",null,{\"text\":\"41.400,00 MAD\"}]}],\"$undefined\"]}],[\"$\",\"$L20\",null,{\"href\":\"/ventes/creances\",\"className\":\"block h-full\",\"children\":[\"$\",\"div\",null,{\"className\":\"card h-full p-4 lift\",\"children\":[[\"$\",\"div\",null,{\"className\":\"flex items-center gap-2.5\",\"children\":[[\"$\",\"span\",null,{\"className\":\"flex size-9 shrink-0 items-center justify-center rounded-[12px] bg-volt-soft text-volt\",\"children\":[\"$\",\"$L21\",null,{\"ref\":\"$undefined\",\"icon\":{\"name\":\"receipt\",\"size\":24,\"node\":[[\"path\",{\"d\":\"M12 17V7\",\"key\":\"pyj7ub\"}],[\"path\",{\"d\":\"M16 8h-6a2 2 0 0 0 0 4h4a2 2 0 0 1 0 4H8\",\"key\":\"1elt7d\"}],[\"path\",{\"d\":\"M4 3a1 1 0 0 1 1-1 1.3 1.3 0 0 1 .7.2l.933.6a1.3 1.3 0 0 0 1.4 0l.934-.6a1.3 1.3 0 0 1 1.4 0l.933.6a1.3 1.3 0 0 0 1.4 0l.933-.6a1.3 1.3 0 0 1 1.4 0l.934.6a1.3 1.3 0 0 0 1.4 0l.933-.6A1.3 1.3 0 0 1 19 2a1 1 0 0 1 1 1v18a1 1 0 0 1-1 1 1.3 1.3 0 0 1-.7-.2l-.933-.6a1.3 1.3 0 0 0-1.4 0l-.934.6a1.3 1.3 0 0 1-1.4 0l-.933-.6a1.3 1.3 0 0 0-1.4 0l-.933.6a1.3 1.3 0 0 1-1.4 0l-.934-.6a1.3 1.3 0 0 0-1.4 0l-.933.6a1.3 1.3 0 0 1-.7.2 1 1 0 0 1-1-1z\",\"key\":\"ycz6yz\"}]]},\"className\":\"$undefined\",\"size\":17}]}],\"$L23\"]}],\"$L24\",\"$L25\"]}]}],\"$L26\"]}],\"$L27\",false]\n23:[\"$\",\"span\",null,{\"className\":\"text-xs leading-tight font-semibold text-muted\",\"children\":\"Créances clients\"}]\n24:[\"$\",\"div\",null,{\"className\":\"mt-3 text-[22px] leading-tight font-bold tracking-[-0.02em] md:text-[26px]\",\"children\":[\"$\",\"$L22\",null,{\"text\":\"10.440,00 MAD\"}]}]\n25:[\"$\",\"div\",null,{\"className\":\"mt-1 text-xs font-medium text-muted\",\"children\":\"2 facture(s) / BL à encaisser\"}]\n26:[\"$\",\"$L20\",null,{\"href\":\"/stock\",\"className\":\"block h-full\",\"children\":[\"$\",\"div\",null,{\"className\":\"card h-full p-4 lift\",\"children\":[[\"$\",\"div\",null,{\"className\":\"flex items-center gap-2.5\",\"children\":[[\"$\",\"span\",null,{\"className\":\"flex size-9 shrink-0 items-center justify-center rounded-[12px] bg-volt-soft text-volt\",\"children\":[\"$\",\"$L21\",null,{\"ref\":\"$undefined\",\"icon\":{\"name\":\"boxes\",\"size\":24,\"node\":[[\"path\",{\"d\":\"M2.97 12.92A2 2 0 0 0 2 14.63v3.24a2 2 0 0 0 .97 1.71l3 1.8a2 2 0 0 0 2.06 0L12 19v-5.5l-5-3-4.03 2.42Z\",\"key\":\"lc1i9w\"}],[\"path\",{\"d\":\"m7 16.5-4.74-2.85\",\"key\":\"1o9zyk\"}],[\"path\",{\"d\":\"m7 16.5 5-3\",\"key\":\"va8pkn\"}],[\"path\",{\"d\":\"M7 16.5v5.17\",\"key\":\"jnp8gn\"}],[\"path\",{\"d\":\"M12 13.5V19l3.97 2.38a2 2 0 0 0 2.06 0l3-1.8a2 2 0 0 0 .97-1.71v-3.24a2 2 0 0 0-.97-1.71L17 10.5l-5 3Z\",\"key\":\"8zsnat\"}],[\"path\",{\"d\":\"m17 16.5-5-3\",\"key\":\"8arw3v\"}],[\"path\",{\"d\":\"m17 16.5 4.74-2.85\",\"key\":\"8rfmw\"}],[\"path\",{\"d\":\"M17 16.5v5.17\",\"key\":\"k6z78m\"}],[\"path\",{\"d\":\"M7.97 4.42A2 2 0 0 0 7 6.13v4.37l5 3 5-3V6.13a2 2 0 0 0-.97-1.71l-3-1.8a2 2 0 0 0-2.06 0l-3 1.8Z\",\"key\":\"1xygjf\"}],[\"path\",{\"d\":\"M12 8 7.26 5.15\",\"key\":\"1vbdud\"}],[\"path\",{\"d\":\"m12 8 4.74-2.85\",\"key\":\"3rx089\"}],[\"path\",{\"d\":\"M12 13.5V8\",\"key\":\"1io7kd\"}]]},\"className\":\"$undefined\",\"size\":17}]}],[\"$\",\"span\",null,{\"className\":\"text-xs leading-tight font-semibold text-muted\",\"children\":\"Valeur du stock\"}]]}],[\"$\",\"div\",null,{\"className\":\"mt-3 text-[22px] leading-tight font-bold tracking-[-0.02em] md:text-[26px]\",\"children\":[\"$\",\"$L22\",null,{\"text\":\"470.316,00 MAD\"}]}],[\"$\",\"div\",null,{\"className\":\"mt-1 text-xs font-medium text-muted\",\"children\":\"29 article(s)\"}]]}]}]\n27:[\"$\",\"div\",null,{\"className\":\"stagger grid grid-cols-1 gap-5 lg:grid-cols-3\",\"children\":[[\"$\",\"section\",null,{\"id\":\"$undefined\",\"className\":\"card min-w-0 lg:col-span-2\",\"children\":[[\"$\",\"div\",null,{\"className\":\"flex items-center justify-between gap-2 px-5 pt-4 pb-1\",\"children\":[[\"$\",\"h2\",null,{\"className\":\"text-[15px] font-bold tracking-[-0.01em]\",\"children\":\"Chiffre d’affaires 2026\"}],\"$undefined\"]}],[\"$\",\"div\",null,{\"className\":\"p-5 pt-3\",\"children\":[\"$\",\"div\",null,{\"data-year-chart\":true,\"children\":[[\"$\",\"div\",null,{\"className\":\"mb-2 flex flex-wrap items-center justify-between gap-2 text-xs\",\"children\":[[\"$\",\"span\",null,{\"className\":\"flex items-center gap-3 text-muted\",\"children\":[[\"$\",\"span\",null,{\"className\":\"flex items-center gap-1\",\"children\":[[\"$\",\"i\",null,{\"className\":\"size-2.5 rounded-sm\",\"style\":{\"background\":\"#10B981\"}}],\" \",[\"$\",\"span\",null,{\"children\":\"En hausse\"}]]}],[\"$\",\"span\",null,{\"className\":\"flex items-center gap-1\",\"children\":[[\"$\",\"i\",null,{\"className\":\"size-2.5 rounded-sm\",\"style\":{\"background\":\"#EF4444\"}}],\" \",[\"$\",\"span\",null,{\"children\":\"En baisse\"}]]}]]}],[\"$\",\"span\",null,{\"className\":\"flex items-center gap-1.5\",\"children\":[[\"$\",\"b\",null,{\"className\":\"rounded-full px-2 py-0.5 tabular-nums\",\"style\":{\"color\":\"#94A3B8\",\"background\":\"#10B98122\"},\"translate\":\"no\",\"data-year-change\":true,\"children\":\"▲ —\"}],[\"$\",\"span\",null,{\"className\":\"text-muted\",\"children\":\"Aucune vente le mois précédent\"}]]}]]}],[\"$\",\"svg\",null,{\"width\":\"100%\",\"height\":\"190\",\"role\":\"img\",\"aria-label\":\"Chiffre d’affaires mois par mois\",\"translate\":\"no\",\"direction\":\"ltr\",\"children\":[[\"$\",\"line\",null,{\"x1\":\"0\",\"y1\":\"168\",\"x2\":\"100%\",\"y2\":\"168\",\"stroke\":\"currentColor\",\"strokeOpacity\":\"0.15\"}],[[\"$\",\"g\",\"0\",{\"data-month\":1,\"data-trend\":\"flat\",\"children\":[[\"$\",\"title\",null,{\"children\":\"Jan : 0,00 MAD\"}],[\"$\",\"rect\",null,{\"x\":\"0%\",\"y\":\"0\",\"width\":\"8.333333333333334%\",\"height\":\"168\",\"fill\":\"transparent\"}],[\"$\",\"rect\",null,{\"x\":\"1.9%\",\"y\":166,\"width\":\"4.533333333333334%\",\"height\":2,\"rx\":\"4\",\"fill\":\"#94A3B8\",\"fillOpacity\":1}],false,[\"$\",\"text\",null,{\"x\":\"4.166666666666667%\",\"y\":\"183\",\"textAnchor\":\"middle\",\"fontSize\":\"10\",\"fill\":\"currentColor\",\"fillOpacity\":\"0.55\",\"children\":\"Jan\"}]]}],[\"$\",\"g\",\"1\",{\"data-month\":2,\"data-trend\":\"flat\",\"children\":[[\"$\",\"title\",null,{\"children\":\"Fév : 0,00 MAD\"}],[\"$\",\"rect\",null,{\"x\":\"8.333333333333334%\",\"y\":\"0\",\"width\":\"8.333333333333334%\",\"height\":\"168\",\"fill\":\"transparent\"}],[\"$\",\"rect\",null,{\"x\":\"10.233333333333334%\",\"y\":166,\"width\":\"4.533333333333334%\",\"height\":2,\"rx\":\"4\",\"fill\":\"#94A3B8\",\"fillOpacity\":1}],false,[\"$\",\"text\",null,{\"x\":\"12.5%\",\"y\":\"183\",\"textAnchor\":\"middle\",\"fontSize\":\"10\",\"fill\":\"currentColor\",\"fillOpacity\":\"0.55\",\"children\":\"Fév\"}]]}],[\"$\",\"g\",\"2\",{\"data-month\":3,\"data-trend\":\"flat\",\"children\":[[\"$\",\"title\",null,{\"children\":\"Mar : 0,00 MAD\"}],[\"$\",\"rect\",null,{\"x\":\"16.666666666666668%\",\"y\":\"0\",\"width\":\"8.333333333333334%\",\"height\":\"168\",\"fill\":\"transparent\"}],[\"$\",\"rect\",null,{\"x\":\"18.566666666666666%\",\"y\":166,\"width\":\"4.533333333333334%\",\"height\":2,\"rx\":\"4\",\"fill\":\"#94A3B8\",\"fillOpacity\":1}],false,[\"$\",\"text\",null,{\"x\":\"20.833333333333336%\",\"y\":\"183\",\"textAnchor\":\"middle\",\"fontSize\":\"10\",\"fill\":\"currentColor\",\"fillOpacity\":\"0.55\",\"children\":\"Mar\"}]]}],[\"$\",\"g\",\"3\",{\"data-month\":4,\"data-trend\":\"flat\",\"children\":[[\"$\",\"title\",null,{\"children\":\"Avr : 0,00 MAD\"}],[\"$\",\"rect\",null,{\"x\":\"25%\",\"y\":\"0\",\"width\":\"8.333333333333334%\",\"height\":\"168\",\"fill\":\"transparent\"}],[\"$\",\"rect\",null,{\"x\":\"26.9%\",\"y\":166,\"width\":\"4.533333333333334%\",\"height\":2,\"rx\":\"4\",\"fill\":\"#94A3B8\",\"fillOpacity\":1}],false,[\"$\",\"text\",null,{\"x\":\"29.166666666666668%\",\"y\":\"183\",\"textAnchor\":\"middle\",\"fontSize\":\"10\",\"fill\":\"currentColor\",\"fillOpacity\":\"0.55\",\"children\":\"Avr\"}]]}],[\"$\",\"g\",\"4\",{\"data-month\":5,\"data-trend\":\"flat\",\"children\":[[\"$\",\"title\",null,{\"children\":\"Mai : 0,00 MAD\"}],[\"$\",\"rect\",null,{\"x\":\"33.333333333333336%\",\"y\":\"0\",\"width\":\"8.333333333333334%\",\"height\":\"168\",\"fill\":\"transparent\"}],[\"$\",\"rect\",null,{\"x\":\"35.233333333333334%\",\"y\":166,\"width\":\"4.533333333333334%\",\"height\":2,\"rx\":\"4\",\"fill\":\"#94A3B8\",\"fillOpacity\":1}],false,[\"$\",\"text\",null,{\"x\":\"37.5%\",\"y\":\"183\",\"textAnchor\":\"middle\",\"fontSize\":\"10\",\"fill\":\"currentColor\",\"fillOpacity\":\"0.55\",\"children\":\"Mai\"}]]}],[\"$\",\"g\",\"5\",{\"data-month\":6,\"data-trend\":\"flat\",\"children\":[[\"$\",\"title\",null,{\"children\":\"Jun : 0,00 MAD\"}],[\"$\",\"rect\",null,{\"x\":\"41.666666666666664%\",\"y\":\"0\",\"width\":\"8.333333333333334%\",\"height\":\"168\",\"fill\":\"transparent\"}],[\"$\",\"rect\",null,{\"x\":\"43.56666666666666%\",\"y\":166,\"width\":\"4.533333333333334%\",\"height\":2,\"rx\":\"4\",\"fill\":\"#94A3B8\",\"fillOpacity\":1}],false,[\"$\",\"text\",null,{\"x\":\"45.83333333333333%\",\"y\":\"183\",\"textAnchor\":\"middle\",\"fontSize\":\"10\",\"fill\":\"currentColor\",\"fillOpacity\":\"0.55\",\"children\":\"Jun\"}]]}],[\"$\",\"g\",\"6\",{\"data-month\":7,\"data-trend\":\"flat\",\"children\":[[\"$\",\"title\",null,{\"children\":\"Jul : 0,00 MAD\"}],[\"$\",\"rect\",null,{\"x\":\"50%\",\"y\":\"0\",\"width\":\"8.333333333333334%\",\"height\":\"168\",\"fill\":\"transparent\"}],\"$L28\",false,\"$L29\"]}],\"$L2a\",\"$L2b\",\"$L2c\",\"$L2d\",\"$L2e\"]]}]]}]}]]}],\"$L2f\",\"$L30\",false,\"$L31\",\"$L32\"]}]\n28:[\"$\",\"rect\",null,{\"x\":\"51.9%\",\"y\":166,\"width\":\"4.533333333333334%\",\"height\":2,\"rx\":\"4\",\"fill\":\"#94A3B8\",\"fillOpacity\":1}]\n29:[\"$\",\"text\",null,{\"x\":\"54.166666666666664%\",\"y\":\"183\",\"textAnchor\":\"middle\",\"fontSize\":\"10\",\"fill\":\"currentColor\",\"fillOpacity\":\"0.55\",\"children\":\"Jul\"}]\n2a:[\"$\",\"g\",\"7\",{\"data-month\":8,\"data-trend\":\"flat\",\"children\":[[\"$\",\"title\",null,{\"children\":\"Aoû : 0,00 MAD\"}],[\"$\",\"rect\",null,{\"x\":\"58.333333333333336%\",\"y\":\"0\",\"width\":\"8.333333333333334%\",\"height\":\"168\",\"fill\":\"transparent\"}],[\"$\",\"rect\",null,{\"x\":\"60.233333333333334%\",\"y\":166,\"width\":\"4.533333333333334%\",\"height\":2,\"rx\":\"4\",\"fill\":\"#94A3B8\",\"fillOpacity\":1}],false,[\"$\",\"text\",null,{\"x\":\"62.5%\",\"y\":\"183\",\"textAnchor\":\"middle\",\"fontSize\":\"10\",\"fill\":\"currentColor\",\"fillOpacity\":\"0.55\",\"children\":\"Aoû\"}]]}]\n2b:[\"$\",\"g\",\"8\",{\"data-month\":9,\"data-trend\":\"flat\",\"children\":[[\"$\",\"title\",null,{\"children\":\"Sep : 0,00 MAD\"}],[\"$\",\"rect\",null,{\"x\":\"66.66666666666667%\",\"y\":\"0\",\"width\":\"8.333333333333334%\",\"height\":\"168\",\"fill\":\"transparent\"}],[\"$\",\"rect\",null,{\"x\":\"68.56666666666668%\",\"y\":166,\"width\":\"4.533333333333334%\",\"height\":2,\"rx\":\"4\",\"fill\":\"#94A3B8\",\"fillOpacity\":1}],false,[\"$\",\"text\",null,{\"x\":\"70.83333333333334%\",\"y\":\"183\",\"textAnchor\":\"middle\",\"fontSize\":\"10\",\"fill\":\"currentColor\",\"fillOpacity\":\"0.55\",\"children\":\"Sep\"}]]}]\n2c:[\"$\",\"g\",\"9\",{\"data-month\":10,\"data-trend\":\"flat\",\"children\":[[\"$\",\"title\",null,{\"children\":\"Oct : 0,00 MAD\"}],[\"$\",\"rect\",null,{\"x\":\"75%\",\"y\":\"0\",\"width\":\"8.333333333333334%\",\"height\":\"168\",\"fill\":\"transparent\"}],[\"$\",\"rect\",null,{\"x\":\"76.9%\",\"y\":166,\"width\":\"4.533333333333334%\",\"height\":2,\"rx\":\"4\",\"fill\":\"#94A3B8\",\"fillOpacity\":1}],false,[\"$\",\"text\",null,{\"x\":\"79.16666666666667%\",\"y\":\"183\",\"textAnchor\":\"middle\",\"fontSize\":\"10\",\"fill\":\"currentColor\",\"fillOpacity\":\"0.55\",\"children\":\"Oct\"}]]}]\n2d:[\"$\",\"g\",\"10\",{\"data-month\":11,\"data-trend\":\"flat\",\"children\":[[\"$\",\"title\",null,{\"children\":\"Nov : 0,00 MAD\"}],[\"$\",\"rect\",null,{\"x\":\"83.33333333333333%\",\"y\":\"0\",\"width\":\"8.333333333333334%\",\"height\":\"168\",\"fill\":\"transparent\"}],[\"$\",\"rect\",null,{\"x\":\"85.23333333333333%\",\"y\":166,\"width\":\"4.533333333333334%\",\"height\":2,\"rx\":\"4\",\"fill\":\"#94A3B8\",\"fillOpacity\":1}],false,[\"$\",\"text\",null,{\"x\":\"87.5%\",\"y\":\"183\",\"textAnchor\":\"middle\",\"fontSize\":\"10\",\"fill\":\"currentColor\",\"fillOpacity\":\"0.55\",\"children\":\"Nov\"}]]}]\n2e:[\"$\",\"g\",\"11\",{\"data-month\":12,\"data-trend\":\"up\",\"children\":[[\"$\",\"title\",null,{\"children\":\"Déc : 44.040,00 MAD\"}],[\"$\",\"rect\",null,{\"x\":\"91.66666666666667%\",\"y\":\"0\",\"width\":\"8.333333333333334%\",\"height\":\"168\",\"fill\":\"transparent\"}],[\"$\",\"rect\",null,{\"x\":\"93.56666666666668%\",\"y\":30,\"width\":\"4.533333333333334%\",\"height\":138,\"rx\":\"4\",\"fill\":\"#10B981\",\"fillOpacity\":1}],[\"$\",\"text\",null,{\"x\":\"95.83333333333334%\",\"y\":24,\"textAnchor\":\"middle\",\"fontSize\":\"10\",\"fontWeight\":\"600\",\"fill\":\"currentColor\",\"fillOpacity\":\"0.65\",\"children\":\"44k\"}],[\"$\",\"text\",null,{\"x\":\"95.83333333333334%\",\"y\":\"183\",\"textAnchor\":\"middle\",\"fontSize\":\"10\",\"fill\":\"currentColor\",\"fillOpacity\":\"0.55\",\"children\":\"Déc\"}]]}]\n2f:[\"$\",\"section\",null,{\"id\":\"$undefined\",\"className\":\"card min-w-0 \",\"children\":[[\"$\",\"div\",null,{\"className\":\"flex items-center justify-between gap-2 px-5 pt-4 pb-1\",\"children\":[[\"$\",\"h2\",null,{\"className\":\"text-[15px] font-bold tracking-[-0.01em]\",\"children\":\"État des encaissements\"}],\"$undefined\"]}],[\"$\",\"div\",null,{\"className\":\"p-5 pt-3\",\"children\":[\"$\",\"div\",null,{\"data-cash-donut\":true,\"children\":[[\"$\",\"svg\",null,{\"viewBox\":\"0 0 42 42\",\"className\":\"mx-auto block size-40\",\"role\":\"img\",\"aria-label\":\"État des encaissements\",\"translate\":\"no\",\"direction\":\"ltr\",\"children\":[[\"$\",\"circle\",null,{\"cx\":\"21\",\"cy\":\"21\",\"r\":\"15.915\",\"fill\":\"none\",\"stroke\":\"currentColor\",\"strokeOpacity\":\"0.1\",\"strokeWidth\":\"5\"}],[[\"$\",\"circle\",\"paid\",{\"cx\":\"21\",\"cy\":\"21\",\"r\":\"15.915\",\"fill\":\"none\",\"stroke\":\"#10B981\",\"strokeWidth\":\"5\",\"strokeDasharray\":\"79.06111111111112 20.938888888888883\",\"strokeDashoffset\":25,\"data-part\":\"paid\"}],[\"$\",\"circle\",\"waiting\",{\"cx\":\"21\",\"cy\":\"21\",\"r\":\"15.915\",\"fill\":\"none\",\"stroke\":\"#F59E0B\",\"strokeWidth\":\"5\",\"strokeDasharray\":\"19.33888888888889 80.66111111111111\",\"strokeDashoffset\":-54.861111111111114,\"data-part\":\"waiting\"}],null],[\"$\",\"text\",null,{\"x\":\"21\",\"y\":\"22\",\"textAnchor\":\"middle\",\"fontSize\":\"7\",\"fontWeight\":\"700\",\"fill\":\"currentColor\",\"children\":\"80%\"}]]}],[\"$\",\"ul\",null,{\"className\":\"mt-3 space-y-1.5 text-sm\",\"children\":[[\"$\",\"li\",\"paid\",{\"className\":\"flex items-center justify-between gap-2\",\"data-legend\":\"paid\",\"children\":[[\"$\",\"span\",null,{\"className\":\"flex items-center gap-2\",\"children\":[[\"$\",\"i\",null,{\"className\":\"size-2.5 shrink-0 rounded-full\",\"style\":{\"background\":\"#10B981\"}}],\" \",[\"$\",\"span\",null,{\"children\":\"Encaissés\"}]]}],[\"$\",\"b\",null,{\"className\":\"tabular-nums\",\"translate\":\"no\",\"children\":\"41.400,00 MAD\"}]]}],[\"$\",\"li\",\"waiting\",{\"className\":\"flex items-center justify-between gap-2\",\"data-legend\":\"waiting\",\"children\":[[\"$\",\"span\",null,{\"className\":\"flex items-center gap-2\",\"children\":[[\"$\",\"i\",null,{\"className\":\"size-2.5 shrink-0 rounded-full\",\"style\":{\"background\":\"#F59E0B\"}}],\" \",[\"$\",\"span\",null,{\"children\":\"En attente\"}]]}],[\"$\",\"b\",null,{\"className\":\"tabular-nums\",\"translate\":\"no\",\"children\":\"10.440,00 MAD\"}]]}],[\"$\",\"li\",\"late\",{\"className\":\"flex items-center justify-between gap-2\",\"data-legend\":\"late\",\"children\":[[\"$\",\"span\",null,{\"className\":\"flex items-center gap-2\",\"children\":[[\"$\",\"i\",null,{\"className\":\"size-2.5 shrink-0 rounded-full\",\"style\":{\"background\":\"#EF4444\"}}],\" \",[\"$\",\"span\",null,{\"children\":\"En retard\"}]]}],[\"$\",\"b\",null,{\"className\":\"tabular-nums\",\"translate\":\"no\",\"children\":\"0,00 MAD\"}]]}]]}],false]}]}]]}]\n30:[\"$\",\"section\",null,{\"id\":\"$undefined\",\"className\":\"card min-w-0 \",\"children\":[[\"$\",\"div\",null,{\"className\":\"flex items-center justify-between gap-2 px-5 pt-4 pb-1\",\"children\":[[\"$\",\"h2\",null,{\"className\":\"text-[15px] font-bold tracking-[-0.01em]\",\"children\":\"Alertes stock\"}],[\"$\",\"$L20\",null,{\"href\":\"/stock?tab=mouvements\",\"className\":\"text-xs text-volt\",\"children\":\"Voir →\"}]]}],[\"$\",\"div\",null,{\"className\":\"p-5 pt-3\",\"children\":[\"$\",\"ul\",null,{\"className\":\"-my-1 divide-y divide-line text-sm\",\"children\":[[\"$\",\"li\",\"15\",{\"className\":\"flex justify-between gap-2 py-1.5\",\"children\":[[\"$\",\"$L20\",null,{\"href\":\"/produits/15\",\"className\":\"truncate hover:text-volt\",\"children\":[[\"$\",\"$L21\",null,{\"ref\":\"$undefined\",\"icon\":{\"name\":\"triangle-exclamation-point\",\"size\":24,\"node\":[[\"path\",{\"d\":\"m21.73 18-8-14a2 2 0 0 0-3.48 0l-8 14A2 2 0 0 0 4 21h16a2 2 0 0 0 1.73-3\",\"key\":\"wmoenq\"}],[\"path\",{\"d\":\"M12 9v4\",\"key\":\"juzpu7\"}],[\"path\",{\"d\":\"M12 17h.01\",\"key\":\"p32p05\"}]],\"aliases\":[\"alert-triangle\",\"triangle-alert\"]},\"className\":\"mr-1 inline text-amber-500\",\"size\":13}],\"Gaz R32 – bouteille 10 kg\"]}],[\"$\",\"span\",null,{\"className\":\"shrink-0 tabular-nums text-muted\",\"children\":[\"2\",\" \",\"U\"]}]]}]]}]}]]}]\n31:[\"$\",\"section\",null,{\"id\":\"$undefined\",\"className\":\"card min-w-0 lg:col-span-2\",\"children\":[[\"$\",\"div\",null,{\"className\":\"flex items-center justify-between gap-2 px-5 pt-4 pb-1\",\"children\":[[\"$\",\"h2\",null,{\"className\":\"text-[15px] font-bold tracking-[-0.01em]\",\"children\":\"Derniers documents\"}],\"$undefined\"]}],[\"$\",\"div\",null,{\"className\":\"p-5 pt-3\",\"children\":[\"$\",\"ul\",null,{\"className\":\"-my-1 divide-y divide-line text-sm\",\"children\":[[\"$\",\"li\",\"15\",{\"children\":[\"$\",\"$L20\",null,{\"href\":\"/achats/15\",\"className\":\"flex items-center justify-between gap-2 py-1.5 hover:text-volt\",\"children\":[[\"$\",\"span\",null,{\"className\":\"min-w-0 truncate\",\"children\":[[\"$\",\"b\",null,{\"children\":\"RET-2026-0002\"}],\" \",[\"$\",\"span\",null,{\"className\":\"text-muted\",\"children\":[\"· \",\"Bon de retour fournisseur\",\" · \",\"Électro Distribution Sud\",\" · \",\"15/12/2026\"]}]]}],[\"$\",\"span\",null,{\"className\":\"flex shrink-0 items-center gap-2\",\"children\":[[\"$\",\"span\",null,{\"className\":\"hidden tabular-nums sm:inline\",\"children\":\"7.800,00 MAD\"}],[\"$\",\"span\",null,{\"className\":\"inline-flex items-center gap-1.5 rounded-full px-2.5 py-1 text-[11px] leading-none font-semibold whitespace-nowrap bg-volt-soft text-volt\",\"children\":[[\"$\",\"i\",null,{\"className\":\"size-1.5 rounded-full bg-volt\"}],\"Validé\"]}]]}]]}]}],[\"$\",\"li\",\"14\",{\"children\":[\"$\",\"$L20\",null,{\"href\":\"/achats/14\",\"className\":\"flex items-center justify-between gap-2 py-1.5 hover:text-volt\",\"children\":[[\"$\",\"span\",null,{\"className\":\"min-w-0 truncate\",\"children\":[[\"$\",\"b\",null,{\"children\":\"BR-2026-0001\"}],\" \",[\"$\",\"span\",null,{\"className\":\"text-muted\",\"children\":[\"· \",\"Bon de réception\",\" · \",\"Électro Distribution Sud\",\" · \",\"14/12/2026\"]}]]}],[\"$\",\"span\",null,{\"className\":\"flex shrink-0 items-center gap-2\",\"children\":[[\"$\",\"span\",null,{\"className\":\"hidden tabular-nums sm:inline\",\"children\":\"7.800,00 MAD\"}],[\"$\",\"span\",null,{\"className\":\"inline-flex items-center gap-1.5 rounded-full px-2.5 py-1 text-[11px] leading-none font-semibold whitespace-nowrap bg-emerald-500/12 text-emerald-700 dark:text-emerald-300\",\"children\":[[\"$\",\"i\",null,{\"className\":\"size-1.5 rounded-full bg-emerald-500\"}],\"Reçu\"]}]]}]]}]}],[\"$\",\"li\",\"13\",{\"children\":[\"$\",\"$L20\",null,{\"href\":\"/achats/13\",\"className\":\"flex items-center justify-between gap-2 py-1.5 hover:text-volt\",\"children\":[[\"$\",\"span\",null,{\"className\":\"min-w-0 truncate\",\"children\":[[\"$\",\"b\",null,{\"children\":\"BC-2/2026\"}],\" \",[\"$\",\"span\",null,{\"className\":\"text-muted\",\"children\":[\"· \",\"Bon de commande\",\" · \",\"Électro Distribution Sud\",\" · \",\"07/12/2026\"]}]]}],[\"$\",\"span\",null,{\"className\":\"flex shrink-0 items-center gap-2\",\"children\":[[\"$\",\"span\",null,{\"className\":\"hidden tabular-nums sm:inline\",\"children\":\"41.400,00 MAD\"}],[\"$\",\"span\",null,{\"className\":\"inline-flex items-center gap-1.5 rounded-full px-2.5 py-1 text-[11px] leading-none font-semibold whitespace-nowrap bg-volt-soft text-volt\",\"children\":[[\"$\",\"i\",null,{\"className\":\"size-1.5 rounded-full bg-volt\"}],\"Envoyé\"]}]]}]]}]}],[\"$\",\"li\",\"12\",{\"children\":[\"$\",\"$L20\",null,{\"href\":\"/achats/12\",\"className\":\"flex items-center justify-between gap-2 py-1.5 hover:text-volt\",\"children\":[[\"$\",\"span\",null,{\"className\":\"min-w-0 truncate\",\"children\":[[\"$\",\"b\",null,{\"children\":\"BC-1/2026\"}],\" \",[\"$\",\"span\",null,{\"className\":\"text-muted\",\"children\":[\"· \",\"Bon de commande\",\" · \",\"Électro Distribution Sud\",\" · \",\"13/12/2026\"]}]]}],[\"$\",\"span\",null,{\"className\":\"flex shrink-0 items-center gap-2\",\"children\":[[\"$\",\"span\",null,{\"className\":\"hidden tabular-nums sm:inline\",\"children\":\"7.800,00 MAD\"}],[\"$\",\"span\",null,{\"className\":\"inline-flex items-center gap-1.5 rounded-full px-2.5 py-1 text-[11px] leading-none font-semibold whitespace-nowrap bg-volt-soft text-volt\",\"children\":[[\"$\",\"i\",null,{\"className\":\"size-1.5 rounded-full bg-volt\"}],\"Envoyé\"]}]]}]]}]}],[\"$\",\"li\",\"11\",{\"children\":[\"$\",\"$L20\",null,{\"href\":\"/achats/11\",\"className\":\"flex items-center justify-between gap-2 py-1.5 hover:text-volt\",\"children\":[[\"$\",\"span\",null,{\"className\":\"min-w-0 truncate\",\"children\":[[\"$\",\"b\",null,{\"children\":\"DP-2026-0001\"}],\" \",[\"$\",\"span\",null,{\"className\":\"text-muted\",\"children\":[\"· \",\"Demande de prix\",\" · \",\"Électro Distribution Sud\",\" · \",\"12/12/2026\"]}]]}],[\"$\",\"span\",null,{\"className\":\"flex shrink-0 items-center gap-2\",\"children\":[[\"$\",\"span\",null,{\"className\":\"hidden tabular-nums sm:inline\",\"children\":\"7.800,00 MAD\"}],\"$L33\"]}]]}]}],\"$L34\",\"$L35\",\"$L36\"]}]}]]}]\n32:[\"$\",\"section\",null,{\"id\":\"$undefined\",\"className\":\"card min-w-0 \",\"children\":[[\"$\",\"div\",null,{\"className\":\"flex items-center justify-between gap-2 px-5 pt-4 pb-1\",\"children\":[[\"$\",\"h2\",null,{\"className\":\"text-[15px] font-bold tracking-[-0.01em]\",\"children\":\"Top produits · 90 jours\"}],\"$undefined\"]}],[\"$\",\"div\",null,{\"className\":\"p-5 pt-3\",\"children\":[\"$\",\"ul\",null,{\"className\":\"-my-1 divide-y divide-line text-sm\",\"children\":[[\"$\",\"li\",\"0\",{\"className\":\"flex justify-between gap-2 py-1.5\",\"children\":[[\"$\",\"span\",null,{\"className\":\"truncate\",\"children\":\"Pompe solaire 3 CV — fourniture et installation\"}],[\"$\",\"span\",null,{\"className\":\"shrink-0 tabular-nums text-muted\",\"children\":\"34.500,00 MAD\"}]]}],[\"$\",\"li\",\"1\",{\"className\":\"flex justify-between gap-2 py-1.5\",\"children\":[[\"$\",\"span\",null,{\"className\":\"truncate\",\"children\":\"Prestation\"}],[\"$\",\"span\",null,{\"className\":\"shrink-0 tabular-nums text-muted\",\"children\":\"5.000,00 MAD\"}]]}],[\"$\",\"li\",\"2\",{\"className\":\"flex justify-between gap-2 py-1.5\",\"children\":[[\"$\",\"span\",null,{\"className\":\"truncate\",\"children\":\"Main d’œuvre et mise en service\"}],[\"$\",\"span\",null,{\"className\":\"shrink-0 tabular-nums text-muted\",\"children\":\"2.500,00 MAD\"}]]}],[\"$\",\"li\",\"3\",{\"className\":\"flex justify-between gap-2 py-1.5\",\"children\":[[\"$\",\"span\",null,{\"className\":\"truncate\",\"children\":\"Déplacement et pose\"}],[\"$\",\"span\",null,{\"className\":\"shrink-0 tabular-nums text-muted\",\"children\":\"1.200,00 MAD\"}]]}]]}]}]]}]\n33:[\"$\",\"span\",null,{\"className\":\"inline-flex items-center gap-1.5 rounded-full px-2.5 py-1 text-[11px] leading-none font-semibold whitespace-nowrap bg-volt-soft text-volt\",\"children\":[[\"$\",\"i\",null,{\"className\":\"size-1.5 rounded-full bg-volt\"}],\"Envoyé\"]}]\n34:[\"$\",\"li\",\"10\",{\"children\":[\"$\",\"$L20\",null,{\"href\":\"/ventes/10\",\"className\":\"flex items-center justify-between gap-2 py-1.5 hover:text-volt\",\"children\":[[\"$\",\"span\",null,{\"className\":\"min-w-0 truncate\",\"children\":[[\"$\",\"b\",null,{\"children\":\"RET-2026-0001\"}],\" \",[\"$\",\"span\",null,{\"className\":\"text-muted\",\"children\":[\"· \",\"Bon de retour client\",\" · \",\"Clinique Al Amal\",\" · \",\"11/12/2026\"]}]]}],[\"$\",\"span\",null,{\"className\":\"flex shrink-0 items-center gap-2\",\"children\":[[\"$\",\"span\",null,{\"className\":\"hidden tabular-nums sm:inline\",\"children\":\"7.800,00 MAD\"}],[\"$\",\"span\",null,{\"className\":\"inline-flex items-center gap-1.5 rounded-full px-2.5 py-1 text-[11px] leading-none font-semibold whitespace-nowrap bg-volt-soft text-volt\",\"children\":[[\"$\",\"i\",null,{\"className\":\"size-1.5 rounded-full bg-volt\"}],\"Validé\"]}]]}]]}]}]\n35:[\"$\",\"li\",\"9\",{\"children\":[\"$\",\"$L20\",null,{\"href\":\"/ventes/9\",\"className\":\"flex items-center justify-between gap-2 py-1.5 hover:text-volt\",\"children\":[[\"$\",\"span\",null,{\"className\":\"min-w-0 truncate\",\"children\":[[\"$\",\"b\",null,{\"children\":\"AV-1/2026\"}],\" \",[\"$\",\"span\",null,{\"className\":\"text-muted\",\"children\":[\"· \",\"Avoir\",\" · \",\"Clinique Al Amal\",\" · \",\"10/12/2026\"]}]]}],[\"$\",\"span\",null,{\"className\":\"flex shrink-0 items-center gap-2\",\"children\":[[\"$\",\"span\",null,{\"className\":\"hidden tabular-nums sm:inline\",\"children\":\"7.800,00 MAD\"}],[\"$\",\"span\",null,{\"className\":\"inline-flex items-center gap-1.5 rounded-full px-2.5 py-1 text-[11px] leading-none font-semibold whitespace-nowrap bg-volt-soft text-volt\",\"children\":[[\"$\",\"i\",null,{\"className\":\"size-1.5 rounded-full bg-volt\"}],\"Validé\"]}]]}]]}]}]\n36:[\"$\",\"li\",\"8\",{\"children\":[\"$\",\"$L20\",null,{\"href\":\"/ventes/8\",\"className\":\"flex items-center justify-between gap-2 py-1.5 hover:text-volt\",\"children\":[[\"$\",\"span\",null,{\"className\":\"min-w-0 truncate\",\"children\":[[\"$\",\"b\",null,{\"children\":\"BL-2/2026\"}],\" \",[\"$\",\"span\",null,{\"className\":\"text-muted\",\"children\":[\"· \",\"Bon de livraison\",\" · \",\"Ferme Tafilalet Agri\",\" · \",\"06/12/2026\"]}]]}],[\"$\",\"span\",null,{\"className\":\"flex shrink-0 items-center gap-2\",\"children\":[[\"$\",\"span\",null,{\"className\":\"hidden tabular-nums sm:inline\",\"children\":\"41.400,00 MAD\"}],[\"$\",\"span\",null,{\"className\":\"inline-flex items-center gap-1.5 rounded-full px-2.5 py-1 text-[11px] leading-none font-semibold whitespace-nowrap bg-emerald-500/12 text-emerald-700 dark:text-emerald-300\",\"children\":[[\"$\",\"i\",null,{\"className\":\"size-1.5 rounded-full bg-emerald-500\"}],\"Livré\"]}]]}]]}]}]\n37:I[60692,[\"$4\",\"$1b\",\"$1c\",\"$1d\"],\"default\"]\n38:I[64856,[\"$4\",\"$1b\",\"$1c\",\"$1d\"],\"default\"]\n3a:I[19896,[\"$4\",\"$1b\",\"$1c\",\"$1d\"],\"default\"]\n3b:I[21262,[\"$4\",\"$1b\",\"$1c\",\"$1d\"],\"default\"]\n3c:\"/_next/static/chunks/0nlztxm-yyb70.js\"\n3d:I[97931,[\"$4\",\"$1b\",\"$1c\",\"$1d\",\"$3c\"],\"default\"]\n3e:I[49462,[\"$4\",\"$1b\",\"$1c\",\"$1d\"],\"default\"]\n39:{\"id\":\"002b3fc6d67818007263453b8165ac7ac73dbda0e5\",\"bound\":null}\n7:[\"$\",\"div\",null,{\"className\":\"min-h-dvh\",\"style\":{\"--banner-h\":\"28px\"},\"children\":[[\"$\",\"div\",null,{\"className\":\"demo-banner no-print fixed inset-x-0 top-0 z-50 flex h-7 items-center justify-center bg-amber-400 px-3 text-center font-semibold text-black\",\"data-demo-banner\":true,\"children\":[\"$\",\"span\",null,{\"children\":[[\"$\",\"span\",null,{\"children\":\"Démonstration · données fictives, effacées après 24 h\"}],\" ·\",\" \",[\"$\",\"a\",null,{\"href\":\"https://app.managesarl.com/inscription\",\"className\":\"underline\",\"data-demo-cta\":true,\"children\":\"Essayer 14 jours gratuitement avec vos données\"}],false]}]}],false,[\"$\",\"$L37\",null,{}],\"$undefined\",null,false,false,[\"$\",\"div\",null,{\"id\":\"paper-defaults\",\"hidden\":true,\"data-bl\":\"a4\",\"data-recu\":\"a4\",\"data-receipt\":\"a5\"}],[\"$\",\"$L38\",null,{\"push\":false,\"lang\":\"fr\",\"dock\":\"ventes\",\"user\":{\"name\":\"Visiteur\",\"roleLabel\":\"Administrateur\"},\"logoutAction\":\"$h39\",\"company\":\"ManageSARL\",\"appName\":\"ManageSARL\",\"logo\":\"none\",\"logoV\":1,\"hide\":[],\"extras\":[],\"role\":\"admin\",\"business\":[]}],[\"$\",\"main\",null,{\"className\":\"px-4 pt-[calc(0.5rem+var(--banner-h,0px))] pb-32 md:ml-[272px] md:px-8 md:pt-[calc(2rem+var(--banner-h,0px))] md:pb-12 print:m-0 print:p-0\",\"children\":[[\"$\",\"$b\",null,{\"fallback\":null,\"children\":[\"$\",\"$L3a\",null,{}]}],[\"$\",\"$L3b\",null,{\"initial\":5,\"limit\":5,\"message\":\"Vous avez atteint la limite de 5 tests IA sur la démo. Créez votre espace gratuit 14 jours sur app.managesarl.com pour continuer !\",\"signup\":\"https://app.managesarl.com/inscription\"}],[\"$\",\"div\",null,{\"className\":\"mx-auto max-w-6xl\",\"children\":[[\"$\",\"$L17\",null,{\"parallelRouterKey\":\"children\",\"error\":\"$3d\",\"errorStyles\":[],\"errorScripts\":[[\"$\",\"script\",\"script-0\",{\"src\":\"/_next/static/chunks/0nlztxm-yyb70.js\",\"async\":true,\"nonce\":\"ZmQ0Y2ZiZGEtZGNlOS00MjM4LWEyNzItMjQwMDhmN2Q2OWM3\"}]],\"template\":[\"$\",\"div\",null,{\"className\":\"page-enter\",\"children\":[\"$\",\"$L1a\",null,{}]}],\"templateStyles\":[],\"templateScripts\":null,\"notFound\":[[[\"$\",\"title\",null,{\"children\":\"404: This page could not be found.\"}],[\"$\",\"div\",null,{\"style\":\"$2:props:children:1:props:children:4:props:notFound:0:1:props:style\",\"children\":[\"$\",\"div\",null,{\"children\":[[\"$\",\"style\",null,{\"dangerouslySetInnerHTML\":{\"__html\":\"body{color:#000;background:#fff;margin:0}.next-error-h1{border-right:1px solid rgba(0,0,0,.3)}@media (prefers-color-scheme:dark){body{color:#fff;background:#000}.next-error-h1{border-right:1px solid rgba(255,255,255,.3)}}\"}}],[\"$\",\"h1\",null,{\"className\":\"next-error-h1\",\"style\":\"$2:props:children:1:props:children:4:props:notFound:0:1:props:children:props:children:1:props:style\",\"children\":404}],[\"$\",\"div\",null,{\"style\":\"$2:props:children:1:props:children:4:props:notFound:0:1:props:children:props:children:2:props:style\",\"children\":[\"$\",\"h2\",null,{\"style\":\"$2:props:children:1:props:children:4:props:notFound:0:1:props:children:props:children:2:props:children:props:style\",\"children\":\"This page could not be found.\"}]}]]}]}]],[]],\"forbidden\":\"$undefined\",\"unauthorized\":\"$undefined\"}],[\"$\",\"$L3e\",null,{}]]}]]}]]}]\nf:[[\"$\",\"meta\",\"0\",{\"charSet\":\"utf-8\"}],[\"$\",\"meta\",\"1\",{\"name\":\"viewport\",\"content\":\"width=device-width, initial-scale=1, viewport-fit=cover\"}],[\"$\",\"meta\",\"2\",{\"name\":\"theme-color\",\"content\":\"#f1f6fc\",\"media\":\"(prefers-color-scheme: light)\"}],[\"$\",\"meta\",\"3\",{\"name\":\"theme-color\",\"content\":\"#080b11\",\"media\":\"(prefers-color-scheme: dark)\"}]]\n3f:I[27201,[\"$4\"],\"IconMark\"]\nc:null\n12:[[\"$\",\"title\",\"0\",{\"children\":\"Tableau de bord · ManageSARL\"}],[\"$\",\"meta\",\"1\",{\"name\":\"description\",\"content\":\"Gestion de stock, ventes et achats\"}],[\"$\",\"link\",\"2\",{\"rel\":\"manifest\",\"href\":\"/manifest.webmanifest\",\"crossOrigin\":\"$undefined\"}],[\"$\",\"meta\",\"3\",{\"name\":\"mobile-web-app-capable\",\"content\":\"yes\"}],[\"$\",\"meta\",\"4\",{\"name\":\"apple-mobile-web-app-title\",\"content\":\"ManageSARL\"}],[\"$\",\"meta\",\"5\",{\"name\":\"apple-mobile-web-app-status-bar-style\",\"content\":\"default\"}],[\"$\",\"link\",\"6\",{\"rel\":\"icon\",\"href\":\"/favicon.ico?v=4\",\"sizes\":\"16x16 32x32 48x48\",\"type\":\"image/x-icon\"}],[\"$\",\"link\",\"7\",{\"rel\":\"icon\",\"href\":\"/favicon.svg?v=4\",\"type\":\"image/svg+xml\"}],[\"$\",\"link\",\"8\",{\"rel\":\"icon\",\"href\":\"/icon.png?v=4\",\"sizes\":\"256x256\",\"type\":\"image/png\"}],[\"$\",\"link\",\"9\",{\"rel\":\"apple-touch-icon\",\"href\":\"/apple-touch-icon.png?v=4\",\"sizes\":\"180x180\",\"type\":\"image/png\"}],[\"$\",\"$L3f\",\"10\",{}]]\n"])</script><script type="module" src="https://static.cloudflareinsights.com/beacon.min.js/vce701823e78c4301a35b7e07294d87301792088814092" integrity="sha512-UKNk8GbxkABxKcXYuLkO16EleLGUkcvJWtpSNmExE0Too3ZaFAxTscNWEc1OdAv5/BikHawapSCaiD2XCmp+Bw==" nonce="" data-cf-beacon="{&quot;version&quot;:&quot;2024.11.0&quot;,&quot;token&quot;:&quot;a7e4357436cf4d4d944f60e3ff029023&quot;,&quot;r&quot;:1,&quot;spa&quot;:2}" crossorigin="anonymous"></script>
<next-route-announcer style="position: absolute;"></next-route-announcer></body></html>
┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32/app-js]
└─$ curl -sk -o /dev/null -w "%{http_code} %{size_download}\n" \
>   -A "Mozilla/5.0" https://app.managesarl.com/api/health
401 25

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32/app-js]
└─$ curl -sk -o /dev/null -w "%{http_code} %{size_download}\n" \
>   -A "Mozilla/5.0" https://app.managesarl.com/inscription
200 25397

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32/app-js]
└─$ cd ~/app-js
-bash: cd: /home/rednapster/app-js: No such file or directory

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32/app-js]
└─$ grep -oE '/_next/static/chunks/[a-zA-Z0-9_-]+\.js' ~/demo.html | sort -u | while read f; do
>   curl -sk -A "Mozilla/5.0" "https://demo.managesarl.com$f" -o "$(basename $f)"
> ^C

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32/app-js]
└─$ grep -oE '/_next/static/chunks/[a-zA-Z0-9_-]+\.js' ~/demo.html | sort -u | while read f; do
>   curl -sk -A "Mozilla/5.0" "https://demo.managesarl.com$f" -o "$(basename $f)"
> done
grep: /home/rednapster/demo.html: No such file or directory

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32/app-js]
└─$ ls
demo.html

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32/app-js]
└─$ grep -hoE '"/api/[a-zA-Z0-9/_-]+"' *.js | sort -u
grep: *.js: No such file or directory

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32/app-js]
└─$ grep -hoE 'fetch\("[^"]+' *.js | sort -u
grep: *.js: No such file or directory

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32/app-js]
└─$ grep -hoE '"/[a-z0-9/_-]+"' *.js | grep -v _next | sort -u | head -80
grep: *.js: No such file or directory

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32/app-js]
└─$ ~/pwenv/bin/python ~/fetch_site.py https://demo.managesarl.com/clients demo-clients.html
TITLE: Connexion · ManageSARL
URL: https://demo.managesarl.com/login

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32/app-js]
└─$ ~/pwenv/bin/python ~/fetch_site.py https://demo.managesarl.com/parametres demo-params.htmlTITLE: Connexion · ManageSARL
URL: https://demo.managesarl.com/login

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32/app-js]
└─$ ~/pwenv/bin/python ~/fetch_site.py https://demo.managesarl.com/produits/15 demo-produit15.html
TITLE: Connexion · ManageSARL
URL: https://demo.managesarl.com/login

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32/app-js]
└─$ ~/pwenv/bin/python - << 'EOF'
> import asyncio
> from playwright.async_api import async_playwright
> async def main():
>     async with async_playwright() as p:
>         b = await p.chromium.launch()
>         ctx = await b.new_context()
>         await ctx.new_page().goto("https://demo.managesarl.com/login/enter")
>         for c in await ctx.cookies(): print(c["name"], "=", c["value"][:20]+"...", "domain:", c["domain"])
>         await b.close()
> asyncio.run(main())
> EOF
Traceback (most recent call last):
  File "<stdin>", line 10, in <module>
  File "/usr/lib/python3.14/asyncio/runners.py", line 205, in run
    return runner.run(main)
           ~~~~~~~~~~^^^^^^
  File "/usr/lib/python3.14/asyncio/runners.py", line 128, in run
    return self._loop.run_until_complete(task)
           ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~^^^^^^
  File "/usr/lib/python3.14/asyncio/base_events.py", line 720, in run_until_complete
    return future.result()
           ~~~~~~~~~~~~~^^
  File "<stdin>", line 7, in main
AttributeError: 'coroutine' object has no attribute 'goto'
<sys>:0: RuntimeWarning: coroutine 'BrowserContext.new_page' was never awaited

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32/app-js]
└─$ cd /mnt/c/WINDOWS/system32/app-js

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32/app-js]
└─$ cat > ~/demo_session.py << 'EOF'
> import asyncio, json, re, os
> from playwright.async_api import async_playwright
>
> BASE = "https://demo.managesarl.com"
> PAGES = ["/", "/clients", "/parametres", "/produits/15", "/ventes/8",
>          "/achats/15", "/abonnement", "/rapports", "/parametres/utilisateurs"]
>
> async def main():
>     async with async_playwright() as p:
>         b = await p.chromium.launch()
>         ctx = await b.new_context()
>         page = await ctx.new_page()
>
>         # 1. Login (auto-session demo)
>         await page.goto(f"{BASE}/login/enter", wait_until="networkidle")
>         await page.wait_for_timeout(6000)
>         print("Logged in as:", await page.title(), "|", page.url)
>
>         # 2. Save session state for reuse
>         await ctx.storage_state(path="demo_state.json")
>         cookies = await ctx.cookies()
>         for c in cookies:
>             print("COOKIE:", c["name"], "=", c["value"][:30], "| domain:", c["domain"])
>
>         # 3. Crawl pages
>         os.makedirs("pages", exist_ok=True)
>         all_chunks = set()
>         for path in PAGES:
>             try:
>                 r = await page.goto(f"{BASE}{path}", wait_until="domcontentloaded", timeout=25000)
>                 await page.wait_for_timeout(3000)
>                 title = await page.title()
>                 print(f"{path} -> {r.status} | {title}")
>                 slug = path.strip("/").replace("/", "_").replace("?", "_") or "home"
>                 with open(f"pages/{slug}.html", "w") as f:
>                     f.write(await page.content())
>                 html = await page.content()
>                 all_chunks |= set(re.findall(r'/_next/static/chunks/[a-zA-Z0-9_\-]+\.js', html))
>             except Exception as e:
>                 print(f"{path} -> ERROR: {e}")
>
>         # 4. Download chunks in the same authenticated session
>         os.makedirs("js", exist_ok=True)
>         print(f"\nDownloading {len(all_chunks)} chunks...")
>         for chunk in sorted(all_chunks):
>             try:
>                 r = await page.request.get(f"{BASE}{chunk}")
>                 name = chunk.split("/")[-1]
>                 with open(f"js/{name}", "wb") as f:
>                     f.write(await r.body())
>             except Exception as e:
>                 print("chunk fail:", chunk, e)
>         await b.close()
>
> asyncio.run(main())
> EOF

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32/app-js]
└─$ ~/pwenv/bin/python ~/demo_session.py
Logged in as: Tableau de bord · ManageSARL | https://demo.managesarl.com/?entree=1
COOKIE: sarl_session = 295f6b3d031aebc8c9538d29e5e095 | domain: demo.managesarl.com
COOKIE: sarl_tenant = visit-2c42c50fc8bc.4356942ef7b | domain: demo.managesarl.com
COOKIE: demo_vid = d527126c0a9a9ec0eccee20629d58c | domain: demo.managesarl.com
/ -> 200 | Tableau de bord · ManageSARL
/clients -> 200 | Clients · ManageSARL
/parametres -> 200 | Paramètres · ManageSARL
/produits/15 -> 200 | Gaz R32 – bouteille 10 kg · ManageSARL
/ventes/8 -> 200 | Ventes · ManageSARL
/achats/15 -> 200 | Achats · ManageSARL
/abonnement -> 200 | Mon abonnement · ManageSARL
/rapports -> 200 | Rapports · ManageSARL
/parametres/utilisateurs -> 404 | ManageSARL

Downloading 29 chunks...

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32/app-js]
└─$ grep -hoE '"/api/[a-zA-Z0-9/_-]+"' js/*.js | sort -u
"/api/admin/notifications"
"/api/admin/push-subscribe"
"/api/ai/devis-style"
"/api/ai/extract-document"
"/api/demo/ai"
"/api/demo/lead"
"/api/demo/page"
"/api/notifications"
"/api/notifications/push"
"/api/officiels/export"
"/api/promo/validate"
"/api/session/check"

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32/app-js]
└─$ grep -hoE 'fetch\("[^"]+' js/*.js | sort -u
fetch("/api/ai/devis-style
fetch("/api/ai/extract-document
fetch("/api/demo/ai
fetch("/api/officiels/export
fetch("/api/promo/validate
fetch("/api/session/check

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32/app-js]
└─$ grep -hoE '"/[a-z0-9/_-]+"' js/*.js | grep -v _next | grep -v node_modules | sort -u | head -80
"//"
"/a/b"
"/abonnement"
"/achats"
"/achats/factures-fournisseurs"
"/achats/nouveau"
"/a/i"
"/api/admin/notifications"
"/api/admin/push-subscribe"
"/api/ai/devis-style"
"/api/ai/extract-document"
"/api/demo/ai"
"/api/demo/lead"
"/api/demo/page"
"/api/notifications"
"/api/notifications/push"
"/api/officiels/export"
"/api/promo/validate"
"/api/session/check"
"/apps"
"/chantier"
"/clients"
"/clients/note"
"/clients/nouveau"
"/clients/rappel"
"/clients/recu"
"/clients/releve"
"/comptabilite"
"/contrats"
"/depenses"
"/depots"
"/fournisseurs"
"/_head"
"/_index"
"/login"
"/m/"
"/m/abonnements"
"/m/assistance"
"/m/automation"
"/m/conges"
"/m/crm"
"/m/documents"
"/m/email"
"/m/employes"
"/m/esg"
"/m/evaluations"
"/m/evenements"
"/m/fabrication"
"/m/location"
"/m/maintenance"
"/m/parc"
"/m/planification"
"/m/plm"
"/m/projet"
"/m/qualite"
"/m/rdv"
"/m/recommandation"
"/m/recrutement"
"/m/social"
"/m/sondage"
"/m/tableur"
"/m/temps"
"/m/terrain"
"/_not-found"
"/nouveau"
"/officiels"
"/paie"
"/parametres"
"/pdfjs/standard_fonts/"
"/pdv"
"/produits"
"/produits/capture"
"/produits/import"
"/produits/nouveau"
"/produits/photos"
"/rapports"
"/recherche"
"/scan"
"/signatures"
"/stock"

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32/app-js]
└─$ cd /mnt/c/WINDOWS/system32/app-js

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32/app-js]
└─$ SESS="sarl_session=295f6b3d031aebc8c9538d29e5e095; sarl_tenant=visit-2c42c50fc8bc.4356942ef7b; demo_vid=d527126c0a9a9ec0eccee20629d58c"

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32/app-js]
└─$ SESS="sarl_session=295f6b3d031aebc8c9538d29e5e095; sarl_tenant=visit-2c42c50fc8bc.4356942ef7b; demo_vid=d527126c0a9a9ec0eccee20629d58c"

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32/app-js]
└─$ UA="Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 Chrome/131.0.0.0 Safari/537.36"

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32/app-js]
└─$ for ep in /api/session/check /api/notifications /api/demo/ai /api/demo/lead \
>           /api/demo/page /api/promo/validate /api/officiels/export \
>           /api/admin/notifications /api/admin/push-subscribe; do
>   echo "=== $ep"
>   curl -sk -A "$UA" -H "Cookie: $SESS" -w "\n[%{http_code}]\n" \
>        "https://demo.managesarl.com$ep" | head -5
> done
=== /api/session/check
{"state":"logged_out"}
[401]
=== /api/notifications
{"error":"Non connecté"}
[401]
=== /api/demo/ai
Introuvable
[404]
=== /api/demo/lead

[405]
=== /api/demo/page

[405]
=== /api/promo/validate

[405]
=== /api/officiels/export
{"error":"Non connecté"}
[401]
=== /api/admin/notifications
{"error":"Non connecté"}
[401]
=== /api/admin/push-subscribe
{"error":"Non connecté"}
[401]

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32/app-js]
└─$ grep -l "demo/ai" js/*.js
js/3j--zgdrxq0f8.js

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32/app-js]
└─$ grep -oE '.{200}demo/ai.{300}' js/<that-file>.js
-bash: that-file: No such file or directory

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32/app-js]
└─$ grep -oE '.{200}demo/ai.{300}' js/*.js
js/3j--zgdrxq0f8.js:=e.i(63676);e.s(["default",0,function({initial:e,limit:i,message:r,signup:l}){let[o,c]=(0,a.useState)(e),[d,m]=(0,a.useState)(!1),h=(0,n.usePathname)();return(0,a.useEffect)(()=>{let e=e=>fetch("/api/demo/ai",{cache:"no-store"}).then(e=>e.ok?e.json():null).then(t=>{t&&(c(t.remaining),e&&0===t.remaining&&m(!0))}).catch(()=>{});return e(),window.addEventListener("demo-ai",e),()=>window.removeEventListener("demo-ai",e)},[h]),(0,t.jsxs)("div",{className:"no-print mx-auto mb-3 flex max-w-6xl justify-end",ch

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32/app-js]
└─$ curl -sk -A "$UA" -H "Cookie: $SESS" -H "Content-Type: application/json" \
>   -w "\n[%{http_code}]\n" \
>   -X POST "https://demo.managesarl.com/api/demo/ai" \
>   -d '{"prompt":"test"}'

[405]

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32/app-js]
└─$ curl -sk -A "$UA" -H "Cookie: $SESS" "https://demo.managesarl.com/api/session/check" -w "[%{http_code}]\n"
{"state":"logged_out"}[401]

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32/app-js]
└─$ curl -sk -A "$UA" -H "Cookie: sarl_session=295f6b3d031aebc8c9538d29e5e095; sarl_tenant=visit-AAAAAAAAAAAA.4356942ef7b; demo_vid=d527126c0a9a9ec0eccee20629d58c" \
>   "https://demo.managesarl.com/api/session/check" -w "[%{http_code}]\n"
{"state":"logged_out"}[401]

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32/app-js]
└─$ cd /mnt/c/WINDOWS/system32/app-js

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32/app-js]
└─$ cat > ~/demo_api_test.py << 'EOF'
> import asyncio, json, base64
> from playwright.async_api import async_playwright
>
> BASE = "https://demo.managesarl.com"
> UA = "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 Chrome/131.0.0.0 Safari/537.36"
>
> async def main():
>     async with async_playwright() as p:
>         b = await p.chromium.launch()
>         ctx = await b.new_context()
>         page = await ctx.new_page()
>         await page.goto(f"{BASE}/login/enter", wait_until="networkidle")
>         await page.wait_for_timeout(6000)
>
>         cookies = await ctx.cookies()
>         full = {c["name"]: c["value"] for c in cookies}
>         print("FULL COOKIES:")
>         for k, v in full.items():
>             print(f"  {k} = {v}  (len={len(v)})")
>
>         # Session check — original
>         async def api(path, cookie_hdr=None, method="GET", data=None):
>             headers = {"User-Agent": UA, "Content-Type": "application/json"}
>             if cookie_hdr: headers["Cookie"] = cookie_hdr
>             r = await page.request.fetch(f"{BASE}{path}", method=method, headers=headers,
>                                          data=data if method == "POST" else None)
>             body = (await r.text())[:200]
>             print(f"[{r.status}] {method} {path} -> {body}")
>
>         await api("/api/session/check")
>         await api("/api/notifications")
>         await api("/api/demo/ai")   # GET returns remaining quota per JS
>         await api("/api/officiels/export")
>
>         # Build cookie header from full values
>         hdr = "; ".join(f"{k}={v}" for k, v in full.items())
>
>         print("\n--- with full cookie header (fetch outside ctx) ---")
>         # Tamper tests with FULL values
>         print("\n--- tenant tampering ---")
>         t = full.get("sarl_tenant", "")
>         for mutated in [t.replace("visit-", "admin-"), t.split(".")[0] + ".DEADBEEF", "visit-000000000000.000000000000"]:
>             h = f"sarl_session={full.get('sarl_session','')}; sarl_tenant={mutated}; demo_vid={full.get('demo_vid','')}"
>             await api("/api/session/check", h)
>
>         # session cookie tampering
>         print("\n--- session tampering ---")
>         s = full.get("sarl_session", "")
>         await api("/api/session/check", f"sarl_session={'0'*len(s)}; sarl_tenant={t}; demo_vid={full.get('demo_vid','')}")
>
>         # drop tenant entirely
>         await api("/api/session/check", f"sarl_session={s}; demo_vid={full.get('demo_vid','')}")
>         await api("/api/session/check", "sarl_session=x")
>
>         # AI quota endpoint (GET returns remaining)
>         print("\n--- AI quota ---")
>         await api("/api/demo/ai")
>
>         await b.close()
> asyncio.run(main())
> EOF

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32/app-js]
└─$ ~/pwenv/bin/python ~/demo_api_test.py
FULL COOKIES:
  sarl_session = dc3476094e1eff367a7e2e747ccab5c0fb3d003b5fc4c984a3a4eab3237fe98d  (len=64)
  sarl_tenant = visit-891c74f90bef.dc594673a5eb2c853164c98c17d9ae18ee4e5abe5a7ff0be5729b39a89ed0153  (len=83)
  demo_vid = ec359c73d87d350e38abb77de91511f5  (len=32)
[200] GET /api/session/check -> {"state":"ok","sub":"exempt","until":null}
[200] GET /api/notifications -> {"items":[{"id":3,"title":"Résumé de la journée","body":"4 vente(s) : 41.400,00 MAD · encaissé : 18.600,00 MAD · 2 signature(s)","url":"/","actionUrl":"","read":false,"at":"2026-12-17 12:54:36"},{"id"
[200] GET /api/demo/ai -> {"remaining":5,"limit":5}
[200] GET /api/officiels/export -> {"company":{"company_name":"ManageSARL","company_form":"S.A.R.L","company_capital":"1.000.000 DHS","company_address":"Lot N°12 Zone Industrielle","company_city":"Casablanca","company_phone":"+212 5 00

--- with full cookie header (fetch outside ctx) ---

--- tenant tampering ---
[401] GET /api/session/check -> {"state":"logged_out"}
[401] GET /api/session/check -> {"state":"logged_out"}
[401] GET /api/session/check -> {"state":"logged_out"}

--- session tampering ---
[401] GET /api/session/check -> {"state":"logged_out"}
[401] GET /api/session/check -> {"state":"logged_out"}
[401] GET /api/session/check -> {"state":"logged_out"}

--- AI quota ---
[200] GET /api/demo/ai -> {"remaining":5,"limit":5}

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32/app-js]
└─$ ~/pwenv/bin/python - << 'EOF'
> import asyncio
> from playwright.async_api import async_playwright
> async def main():
>     async with async_playwright() as p:
>         b = await p.chromium.launch()
>         for i in range(3):
>             ctx = await b.new_context()
>             page = await ctx.new_page()
>             await page.goto("https://demo.managesarl.com/login/enter", wait_until="networkidle")
>             await page.wait_for_timeout(5000)
>             r = await page.request.get("https://demo.managesarl.com/api/demo/ai")
>             print(f"Session {i}: {r.status} {await r.text()}")
>             await ctx.close()
>         await b.close()
> asyncio.run(main())
> EOF
Session 0: 200 {"remaining":5,"limit":5}
Session 1: 200 {"remaining":5,"limit":5}
Session 2: 200 {"remaining":5,"limit":5}

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32/app-js]
└─$ grep -oE '.{150}promo/validate.{300}' js/*.js
js/240nqytg46z3c.js:(!1),[H,Z]=(0,a.useState)(""),J=(0,a.useRef)(null),[G,W]=(0,a.useState)(!1);async function Y(){let e=E.trim();if(e){R(!0);try{let t=await fetch("/api/promo/validate",{method:"POST",headers:{"content-type":"application/json"},body:JSON.stringify({code:e,plan:r,period:_})});D(await t.json())}catch{D({valid:!1})}R(!1)}}let Q=T&&T.valid&&T.code?T:null,K=Q?Q.final:A,X=I?N:y;async function ee(e){let t=e;if(!t)return;if(t.type&&t.type.startsWith("image/")&&t.size<=0x

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32/app-js]
└─$ ~/pwenv/bin/python - << 'EOF'
> import asyncio
> from playwright.async_api import async_playwright
> async def main():
>     async with async_playwright() as p:
>         b = await p.chromium.launch()
>         ctx = await b.new_context()
>         page = await ctx.new_page()
>         await page.goto("https://demo.managesarl.com/login/enter", wait_until="networkidle")
>         await page.wait_for_timeout(5000)
>         r = await page.request.get("https://demo.managesarl.com/api/officiels/export")
>         print((await r.text())[:3000])
>         await b.close()
> asyncio.run(main())
> EOF
{"company":{"company_name":"ManageSARL","company_form":"S.A.R.L","company_capital":"1.000.000 DHS","company_address":"Lot N°12 Zone Industrielle","company_city":"Casablanca","company_phone":"+212 5 00 00 00 00","company_email":"contact@exemple.ma","company_ice":"000000000000000","company_if":"00000000","company_rc":"0000","company_patente":"00000000","company_cnss":"0000000","company_rep":"","company_bank":"Banque exemple","company_rib":"000 000 0000000000000000 00","invoice_footer":"","closing_text":"Nous restons à votre disposition pour tout renseignement complémentaire.","print_header":"full","print_coords_pos":"top","doc_style":"","print_rib":"facture","theme_color":"#03a3ff","currency":"MAD","signature_label":"La Direction","print_hide_empty":"1","logo_size":"","logo":"data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAk8AAAB4CAYAAADrJxZSAAAACXBIWXMAAAsTAAALEwEAmpwYAAAgAElEQVR4nO2dCbQdVZWG6wFJWvNya++6ee91NIKttraKYzth4zxBg2K3igKCQyuDE4hKEESCIODEIKDYIKAgtogyGBAQQdRGINgMyigiRklkyIAikum9Xhv2jfVO6t5bdYYa7v2/tc5arPBu1a5TdU79dc4eoggAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAYECYP3/+Y5IkeT0zH0JElxDRTUS0lIj+xsxTaOgDbmgfyDOsz7I805cw80J51uWZr3rcAQAAaCCzZ88eZ+bPMPN9Vb/k0NAHXG4fyDO/cHR0dKzqcQgAAKAhENFuRPQARAtEy5A/A6uIaJeqxyMAAICaQ0QH1uClhYY+mKpRH+xf9bgEAABQ4xWnGryo0NAHUzXrg0lm3qnq8QkAAKCGPk7Yqqv8JY3Gte2Dlb18oEbiOH41Mx/DzIuYeTEzX+vSiOjnRHR2kiQfZebNPY3zptgJAACNQJ3Dq35BoaEPpmrcBwuzBs5WzPzLwCdew8wnjI2NjToM8EbYCQAATUFCsxFVV/mLGY1r3wf3TktjIN7kzLy6RANuaLfbjys6wJtiJwAANAlmfkMNXkxo6IOpuvdBkiSvfWTQ6PbXmgqMWFwkEVVT7CwKEf0wtXV49ejo6NyooTDzaemt0KrtAQDkA1t21b+U0bgRfUBEB8uYmcnMv63QiE/lHNtNsbMwRHR33z3VBtBqtV5g9lvVNgEA8qHZlSt/MaGhD7jmfUBEF0VJkry3YiMeyLOq0xQ7PYmn5U30tSKi75j9VrVNAIB8ENEtVb+U0NAH3IA+IKJfRxqpVrUh2/cb2E2x05N4knN9JGoQcRz/EzOvNa+jarsAAPkgomVVz7Fo6ANuQB/IO1sGzB9rYEjfLbGm2OlRPC2JomhG1BCY+fisPqvaLgBAPlDkt/qXMho3og9krEQVOWCb7YR+A7spdvoST3qDGlFPp9VqJUT0YNY1VG0bACAfNZhf0dAHU03pg1oMGCL6WhMGdh47fYonZr5RkoFGNUcc3Ls+YACARlD1/IqGPuAG9UEtBgzEU1fxJG3bqMbMmzfvsZI0DOIJgGZT9XsADX3ADeqDWgwYiKe/iyci+jMz/z7VPz+JagwRfcC4l3+Y9oABABpB1e8BNPQBN6gPmiSeJptgp+u2nfoOHW2ce6uonmzKzL9J2f4QM3922gMGAGgEVc+vaOgDblAfNEk8La/aTmY+vAyfpyRJXm+c93tRDWHmtxv38WQzS3HVNgIA8lGD+RUNfTDVlD5okngKXQg4T3t/GeJpfHx8wijQub7dbj8tqhlEdE3a7na7/UJmPmbaAwYAaAQ1mF/R0AdTTemDJomnwyq2U7YNn1CGeCKiLZj5COPfTopqRBzHrzLsu0b+nZlPnfaAAQAaQcXz6zoi+hUznyJ+lET0MmZ+FjNvniRJS+2Lx8bG/jGO4yfFcfx8Zt6OiD4sH2xEdGEJuxPXpet2WrZ7PL87/+rBpnS7Q99HK0K5ypC9zRtcROrQqh4wucWTZrBeXaGd54eatEzxNGfOnH9WAbUu9e8Pz507d15UE3Sy2mBzHMfvkX9n5u9Pe8AAAI2gorn/qiRJ/mvOnDltD5cwwszPZOY9mPmb3XLPWbbfeLBP3mPv9tyHQYuvJ0ny+DiOX83MezLzsUR0U1U2E9EbK3z/N1c8CeZqTIn2Pdhut//F5oZb+jw9Xf/9LMOOz0U1QL8IN3yVENGftthii3/Q/3fZtAcMANAISp5TryKilwe+nms92nyYr4TCnhM+BxVPXa7hKcz8MQchBfFUQRTbpkR0QZmDXOq1JUny1pAPY8a23bPl3+M4fq4hUh6I45iiipGvOqOPFnTzTavWUgBAXsoqa6F1O4Mn//Usnrb0ZRcRXdxk8WSs9O1opqeBeKpvCoAZUialpNQF9yRJ8rooMKZ4iuP4X1P/7xLDpv2iChG/r/SXkynozH3pkLbIeYnoTZra4XLJjyX26Lnv1yrxV0j6BP3K3SykPTltfhIz70tEZ0oGeUkwq

┌──(rednapster㉿NAPSTER-PC)-[/mnt/c/WINDOWS/system32/app-js]
└─$
