+++
date = "2026-12-13T21:02:40-06:00"
tags = ["security", "privacy", "cryptography", "pqc", "linux", "devops", "tech", "ssh", "openpgp", "tls"]
title = "Practical Post-Quantum Cryptography"
topics = ["security", "tech", "devops"]
description = "Implementing hybrid post-quantum cryptography across personal infrastructure using OpenSSH, TLS, and OpenPGP."
+++

# Introduction

As part of doing the work I cover in this blog post, I also fixed a few other odd issues here and there around my site.  I'm going to make an effort to continue improving this site and posting more often moving forward.

I started writing this post on December 5th, but was unable to finish it as quickly as I hoped and ended up writing in several sessions finally completing it on December 13th.

## What Has Led Up To This Over The Last Two Weeks

As you probably are aware unless you've been living under a rock, this week has been a wild time in the world of cryptography.  Before this week even began, going into the Thanksgiving holiday there were rumors swirling about catastrophic findings within OpenAI and Anthropic.  Anthropic had squirreled away 21 cryptographers who later formed the CIRG (Cryptography Incident Review Group) and Twitter was going crazy with FUD.  Then this week happened.   

Here is a brief timeline:

Monday Nov 30: [Anthropic releases four papers identifying a new sub-exponential attack against ML-KEM](https://x.com/AnthropicAI/status/2127538548119339339) and CIRG publishes an [analysis of this work](https://cirg.org/statements/1/). 

Tuesday Dec 1: The Internet freaks out, even though the above is almost a nothingburger

Wednesday Dec 2: The [NSA publishes an advisory](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) warning everyone to "immediately" migrate to post-quantum cryptography due to "recent discoveries that impact the security of some cryptographic systems currently in use".  

Responses on Dec 2:
* [WireGuard v2 work begins for PQC](https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html)
* [Filippo Valsorda analyzes](https://words.filippo.io/nsa-advisory/) the advisory and related developments and suggests 256-bit ECC may be broken
* [Ryan Hurst](https://unmitigatedrisk.com/2026/12/why-the-nsa-wants-you-to-hurry/) takes a more tempered view
* [OpenAI](https://openai.com/index/joint-statement-post-quantum-cryptography/) vague-posts and simply says it "strongly supports the guidance issued by the US Government"

Responses on Dec 3:
* [Tailscale begins support for PQC](https://tailscale.com/blog/pqc-key-exchange) and [docs](https://tailscale.com/docs/concepts/post-quantum-cryptography)
* [Latacora emphasizes their 2024 PQC recommendations](https://www.latacora.com/blog/post-quantum-right-answers-december-2026/)
* [Bruce Schneier writes](https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html) "I just heard from a reliable source that ECC P-256 was broken."
* [XDA Developers reports](https://www.xda-developers.com/google-rushed-replace-cryptographic-signing-key-chrome-before-nsa/) that Google replaced its P-256 signing key for Chrome just 11 days prior to the NSA advisory being published.
* [Cloudflare announces](https://blog.cloudflare.com/project-quantum-leap/) that they are going to be fully PQ by EOY 2027
* [Google announces](https://blog.google/security/keeping-https-connections-safe-in-chrome/) they are ending support for P-256 certificates in Chrome by March 2027
* [Mozilla announces](https://blog.mozilla.org/en/mozilla/post-quantum-transition/) that Firefox is also transitioning away from P-256 but without a hard date
* [Let's Encrypt published](https://letsencrypt.org/2026/12/03/crypto-algorithms) its updated PQC plans, including an intent to accelerate support for issuing MTCs and a recommendation that all ACME clients requesting ECDSA certs switch to requesting P-384 certificates.

Responses on Dec 4:
* [Rust announces](https://rustfoundation.org/media/rust-post-quantum-cryptography-and-you/) an intent to accelerate their PQC efforts; hybrids are largely already supported in rustls
* [Others](https://www.int08h.com/post/how-cooked-are-your-keys/) [write](https://neilmadden.blog/2026/12/04/is-elliptic-curve-crypto-broken/) [as](https://soghoian.net/blog/silence-at-nist-panic-on-x/) evidence mounts that the rumor is likely related to P-256

Responses on Dec 5:
* [Anthropic](https://www.anthropic.com/news/joint-statement-cryptography) and [OpenAI](https://openai.com/index/joint-statement-recent-advances-cryptography/) publish a joint statement saying they had independently found the same cryptographic issue, but providing no additional confirmation of the actual problem.
* [Wired publishes](https://www.wired.com/story/ai-vagueposting-is-fueling-encryption-panic/) an article complaining about the absurd level of FUD and vagueposting this week, which I think we all feel
* [OpenSSH makes](https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8) the new default key type ECDSA P-384 instead of Ed25519

## So Why Did I Do This?

I don't have any particular knowledge of what was found; however, at this point it seems prudent to take immediate and expedient action to improve and harden any systems I have direct control of.  There is essentially no downside other than some administrative effort for doing so, and the upside is unknown but potentially significant.  Therefore I invested parts of Dec 3rd and Dec 4th in taking the actions I lay out in this blog post, and Dec 5th writing this.

## Why Should You Use This as Guidance?

My background is in systems operations, security, compliance, and implementation of cryptography (e.g. I'm not a mathematician).  While I'm currently in a Product role, I still actively maintain many systems for my own personal use, and take a practitioner's view of operations.  While I'm not going to claim perfection, I'm sharing what actions I have personally taken on my own systems based on the best available information I have as of today.

## Reviewing the NSA Advisory Together

Before you begin, you should review the [NSA advisory](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) and particularly the referenced [PDF entitled "Immediate Actions to Push Toward Post-Quantum"](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF).  

The key element is to inventory your current systems and infrastructure, key material, and use cases.  Understand that you may need or have different keys and algorithms in use for Encryption, Authentication, and Signing independently of one another.  After inventorying, you need to assess your current security posture and identify a plan of action by triaging the systems and implementing remediations in priority order.  Finally you need to implement the identified remediations.  This may necessitate other modernization efforts like operating system upgrades, hardware replacement, or other actions.

The NSA and NIST are making a very clear set of recommendations.  You should use pure-PQC when possible, and hybrid only when that is not an option.  Personally, I do *not* agree with that set of recommendations, and I directly prefer hybrid approaches because it means that if either algorithm has a weakness the other is still present; both need to be broken for an attacker to succeed.  The trade-off is a reduction in performance, which I find acceptable in 2026.

NSA recommends using AES-256, ML-KEM-1024, ML-DSA-87, and SHA-2 with either SHA-384 or SHA-512.  It further says that SHA-3 is allowed with either SHA3-384 or SHA3-512 and that LMS-SHA-256/192 is allowed.

Personally, based on available public information, I am going to preference hybrids that use X448 + ML-KEM-1024 when possible, followed by hybrids that use P-384 + ML-KEM-1024, followed by hybrids that use X25519 + ML-KEM-768, followed by hybrids that use X25519 + SNTRUP761 for key establishment (KEX), and for signing and authentication I will prioritize hybrids utilizing Ed448 + ML-DSA-87 when possible, followed by hybrids utilizing P-384 ECDSA + ML-DSA-87, followed by hybrids utilizing Ed25519 + ML-DSA-44.

Some additional reading worth doing for those inclined is the relevant RFCs that have been proposed:

* [draft-ietf-sshm-composite-sigs](https://datatracker.ietf.org/doc/draft-ietf-sshm-composite-sigs/) for hybrid ML-DSA / Ed25519 in OpenSSH
* [RFC9941](https://datatracker.ietf.org/doc/rfc9941/) for NTRU Prime + X25519 KEX in OpenSSH
* [RFC10024](https://datatracker.ietf.org/doc/rfc10024/) for PQ/T Hybrid Key Exchange in TLS 1.3
* [RFC10042](https://datatracker.ietf.org/doc/rfc10042/) for PQ/T Hybrid Key Exchange in OpenSSH
* [RFC9980](https://datatracker.ietf.org/doc/rfc9980/) for PQC in OpenPGP


# What is Post-Quantum Cryptography and Why Does it Matter?

Post-Quantum Cryptography is a set of algorithms designed using new mathematical techniques that are supposed to be resistant to known attacks that could be performed in the future by powerful enough quantum computers, such as [Shor's Algorithm](https://en.wikipedia.org/wiki/Shor%27s_algorithm) and [Grover's Algorithm](https://en.wikipedia.org/wiki/Grover%27s_algorithm).  While no extant cryptographically relevant quantum computers exist right now, there is an attack called [Harvest Now, Decrypt Later (HNDL)](https://en.wikipedia.org/wiki/Harvest_now,_decrypt_later) that relies on the declining cost of storage to make it possible for attackers to harvest encrypted transmissions now and break them later once cryptographically relevant quantum computers become available.

More to the point given the last two weeks, though, these attacks may not even require quantum computers.  I think I'm in agreement with some others who have been saying we should be calling this "Post-AI Cryptography" because new classical attacks that can be run on very large computer clusters like those suspected against P-256 mean that we should all be moving towards better ciphers and cryptosystems now, rather than continuing to wait.

One thing that's very important to understand is that for the NIST PQC standards they've made a hard split between Encryption (for key encapsulation) served by ML-KEM (Kyber) and Signing/Authentication (which requires signing) served by ML-DSA (Dilithium).  This is different than RSA, where a single asymmetric algorithm is used for all three functions, and so it is important to understand that this has subtle operational differences from what you may be used to.  As of today, there are valid implementations in up-to-date systems for PQC for key exchange (KEX) using hybrid or pure-PQ approaches, but many systems still lack full support for PQC authentication.  Rather than wait, everyone can go ahead and update the key exchange to PQC now.

I'm not going to say more on this topic, as this post isn't intended to be a PQC explainer; it's more focused on the actual things I did to upgrade so that you can hopefully find it helpful and do the same.

# Inventory

I began my inventory process by reviewing the systems I wanted to harden with PQC.  I identified in particular that the following systems would be relevant:

* MacBook Pro M5 Max running macOS 26.7.3
* Framework 13 AMD 7840U laptop running Arch Linux
* Personal web VPS on DigitalOcean running Debian 13
* Personal physical server running Debian 13
* Cloudflare configuration for fronting my website
* My personal OpenPGP keypair/identity
* My personal YubiKeys
* Anything related to accessing my hosted services for visitors (www)
* Anything related to administrative access to systems (ssh)
* Tailscale that I set up between my laptops and servers
* Code signing and SSH transport for Git and GitHub
* 1Password SSH agent
* Encrypting/securing time synchronization via NTS rather than NTP

While getting a list of all my keys and identities was important, it was also important to fully inventory current configuration, software dependencies that have cryptographic functions, and which external service providers I might need to validate configuration or support for PQC on.  As an example, I identified that OpenSSH 10.0 was in use in Debian 13 "Trixie" and I needed to update to OpenSSH 10.6 to get PQC authentication, which required me to update servers to Debian 14 "Forky" which is a "testing" release.

# Assess

I started reviewing the latest available release notes for each of the identified systems and their software-related dependencies.  My goal was to identify a path forward for each of these and clearly define what I will do during implementation.

| System | Cryptographic Function | Decision |
|:-------|:-----------------------|:---------|
| OpenSSH | SSH Key Exchange | Enforce Hybrid PQC |
| OpenSSH | SSH Host Authn   | Enforce Hybrid PQC |
| OpenSSH | SSH User Authn   | Prefer Hybrid PQC, Retain Compatibility |
| Nginx   | TLS Key Exchange | Enforce Hybrid PQC |
| Nginx   | TLS Version      | Enforce TLS 1.3 |
| Nginx   | HTTP Versions    | Enable QUIC / HTTP/3 |
| Certbot | TLS Cert Authn   | Issue P-384 Certificates |
| OpenPGP | Signing          | Introduce new PQ keypair |
| OpenPGP | Encryption       | Introduce new PQ keypair |
| OpenPGP | Web of Trust     | Retain and Cross-Sign Legacy Certs|
| Git     | Commit Signing   | Retain Ed25519 |
| YubiKey | OATH/FIDO2       | Retain Until PQ Available |
| Tailscale | WireGuard      | Hybrid PQC with >=1.106 |
| 1Password | SSH Agent      | Retain, but disuse |
| Time Sync | NTS            | Implement NTS |
| Cloudflare | CDN TLS       | Enable Hybrid PQC |
| Cloudflare | CDN to Origin | Enforce Hybrid PQC Full (Strict) |

As I noted above, Hybrid PQC authentication in OpenSSH requires a minimum version of OpenSSH 10.6 which is available on Arch Linux (Framework 13 laptop), in Homebrew (MacBook Pro laptop), and in Debian 14 "Forky" the current testing distribution.  So the decisions above are end decisions, but necessitate many steps along the way to actually implement, like upgrading servers from Debian 13 to Debian 14.


# Implement

I am not going to cover the upgrade steps for Debian 14 "Forky" in this blog post, however everything beyond this assumes that you've taken the necessary steps to upgrade your operating system and server software to support PQC, which in my case included OpenSSH 10.6, OpenSSL 3.6.5, Tailscale 1.106.5, and nginx 1.31.11.  Performing those upgrades is left as an exercise for the reader and is assumed throughout.

## Updating TLS and Cloudflare

In this section we're going to take a series of steps that will result in having PQC supported at the edge (Cloudflare), PQC enforced between Cloudflare and our origin server, and using newly issued P-384 certificates from Let's Encrypt.  Additionally, we'll set up and ensure that HTTP/3 / QUIC are working properly on our origin and edge. Supporting PQC, negotiating PQC, and enforcing PQC are three different things, and in this section we'll be negotiating PQC at the edge and enforcing PQC at the origin and using explicit validation to make sure our configuration changes have the effect we expect using `openssl s_client`.

### Configuring Nginx for Hybrid PQC and HTTP/3 / QUIC

In my Nginx setup, I had previously set things up so that I have a subdirectory in `/etc/nginx` that contains additional configuration I can import from, which was built on something I originally got from [nginxconfig.io](https://www.digitalocean.com/community/tools/nginx#?).  Unfortunately it's not so straightforward to do everything here through the webtool, so I'm going to provide includes and configuration as we go.

The first step is going to be setting up those includes.  We'll need three: `quic.conf`, `tls.conf`, and optionally `security.conf`.  

**quic.conf**
```nginx
# Enable HTTP/3
http3 on;

# Validate client addresses before completing handshakes
quic_retry on;

# Limit concurrent HTTP/3 streams
http3_max_concurrent_streams 128;

# Advertise HTTP/3 availability
add_header Alt-Svc 'h3=":443"; ma=86400' always;
```

**tls.conf**
```nginx
# TLS protocol policy
ssl_protocols TLSv1.3;

# Require hybrid post-quantum key establishment
ssl_conf_command Groups X25519MLKEM768;

# Restrict TLS 1.3 authenticated encryption to 256-bit keys
ssl_conf_command Ciphersuites TLS_AES_256_GCM_SHA384:TLS_CHACHA20_POLY1305_SHA256;

# Disable early data to prevent replay attacks
ssl_early_data off;

# Disable session resumption for now
ssl_session_tickets off;
ssl_session_cache off;
```

**security.conf**
```nginx
# Security headers
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-XSS-Protection "0" always;
add_header X-Content-Type-Options "nosniff" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Content-Security-Policy "default-src 'self' https: data: blob: 'unsafe-inline'; object-src 'none'; base-uri 'self'; frame-ancestors 'self'; upgrade-insecure-requests" always;
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
add_header Permissions-Policy "camera=(), microphone=(), geolocation=()" always;

# Preserve inherited headers when locations add their own
add_header_inherit merge;

# Restrict access to hidden files
location ~ /\.(?!well-known(?:/|$)) {
  deny all;
}
```

Once you've got these in place, you need to go configure each of your sites correctly.  I've been using split configurations with a `sites-available` directory and a symlink in a `sites-enabled` directory that gets included in my main `nginx.conf`.

**example.conf**
```nginx
server {
  # HTTP/1.1 and HTTP/2 over TCP
  listen 443 ssl default_server;
  listen [::]:443 ssl default_server;
  http2 on;

  # HTTP/3 over QUIC (UDP)
  listen 443 quic reuseport default_server;
  listen [::]:443 quic reuseport default_server;

  server_name www.example.com;
  root /var/www/example.com/public;

  # SSL certificates
  ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
  ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
  ssl_trusted_certificate /etc/letsencrypt/live/example.com/chain.pem;

  # TLS and post-quantum cryptographic policy
  include nginxconfig.io/tls.conf;

  # QUIC and HTTP/3
  include nginxconfig.io/quic.conf;

  # Security headers
  include nginxconfig.io/security.conf;

  # Logging
  access_log /var/log/nginx/example.com.access.log;
  access_log /var/log/nginx/example.com.crypto.log crypto;
  error_log /var/log/nginx/example.com.error.log warn;

  # Additional configuration
  include nginxconfig.io/general.conf;
}

# HTTP redirect
server {
  listen 80;
  listen [::]:80;

  server_name example.com;

  include nginxconfig.io/letsencrypt.conf;

  location / {
    return 301 https://www.example.com$request_uri;
  }
}
```

The primary element when setting up Nginx is restricting negotiation on the server side to only TLS 1.3 with Hybrid PQC key exchange and strong (256-bit) symmetric ciphersuites.

```nginx
# TLS protocol policy
ssl_protocols TLSv1.3;

# Require hybrid post-quantum key establishment
ssl_conf_command Groups X25519MLKEM768;

# Restrict TLS 1.3 authenticated encryption to 256-bit keys
ssl_conf_command Ciphersuites TLS_AES_256_GCM_SHA384:TLS_CHACHA20_POLY1305_SHA256;
```

One additional change I made which you may have noted is that I added a specific log that tracks cryptographic negotiations.  This makes it easy to verify how this is working between our edge and origin later and can be the basis for flagging anything that looks suspect in the future.

```nginx
access_log /var/log/nginx/example.com.crypto.log crypto;
```

To do this, I had to create a new format named `crypto` for logging in my main `nginx.conf`, using the format declaration block below within the http {} context.

```nginx
log_format crypto '$time_iso8601 $remote_addr '
                  'host=$host protocol=$server_protocol '
                  'tls=$ssl_protocol cipher=$ssl_cipher '
                  'kex=$ssl_curve resumed=$ssl_session_reused '
                  'status=$status request="$request"';
```

You may have also noted two parameters to the listen directive that you probably aren't using today in Nginx; `default_server` and `reuseport`.

`default_server` should only be specified on a single virtual host per address, port, and transport combination.  This essentially makes that virtual host the default one used by Nginx when a connection is established, before virtual host selection occurs based on TLS SNI or the HTTP Host header.  This was important for me because changing things resulted in the load order changing on my server for the configs and caused my Cloudflare health checks to fail.  By forcing this path, my health checks passed (and I also fixed them to include a Host header).

`reuseport` should only be specified once per shared QUIC listening socket. This sets the `SO_REUSEPORT` socket option which means all of your Nginx workers can have their own listening socket on the same IP and port.  This improves throughput and parallelism and is important for getting the most performance out of QUIC.  This is specifically recommended when setting up QUIC in the [Nginx documentation](https://nginx.org/en/docs/quic.html).  Because it's a property of the socket and not the virtual host, it only needs to be specified once on your primary virtual host and all virtual hosts sharing that listener with QUIC enabled can benefit from it.

One other important note which caught me up a bit, is that you need to enable UDP/443 through both the firewall running on your web server as well as any upstream firewalls for QUIC to work.  I found out while setting this up that I was blocking UDP/443 in the DigitalOcean firewall, even though I had allowed it on my server.

Once you've got everything set up, the last step is to reload Nginx after validating the configuration, which you can do in one command

`nginx -t && systemctl reload nginx`

If no errors are found, you're ready to move onto the next thing.

### Migrating Let's Encrypt TLS Certificates from RSA to ECDSA P-384

An important note is that Let's Encrypt does not yet issue PQC certificates. While that's the case, we should still follow the guidance from the NSA advisory and use P-384 or RSA-3072+ rather than P-256 or RSA-2048 for certificates which provide an improvement using classical cryptography.  Given the size of RSA-4096 certificates, P-384 should be more performant, and is very straightforward to do with Let's Encrypt and Certbot.

Before we go too far along, we want to inventory the certificates set up in Certbot and what we're actually using in Nginx.  You can do that by first checking Certbot with `certbot certificates` and then parsing the Nginx config to look for certificate declarations with `nginx -T 2>/dev/null | grep -E 'server_name |ssl_certificate '`

Once you know which certificates to migrate, you can do that by forcing a renewal with Certbot and specifying the appropriate key type and parameters as below:

```bash
certbot renew \
    --cert-name example.com \
    --key-type ecdsa \
    --elliptic-curve secp384r1 \
    --force-renewal
```

Note that Let's Encrypt has issuance rate limits, so you should not repeatedly force a renewal and only do this once per certificate lineage.

After you've renewed all of your relevant certificates, you should make sure that the renewal configuration for CertBot got updated.  This should have happened automatically, but it's good to be sure.  You can do that with `grep -E '^(key_type|elliptic_curve) *=' /etc/letsencrypt/renewal/*.conf`. 

Next you should update your Certbot configuration so your default for new certificate issuance is also P-384, which you can do by setting the same values in `/etc/letsencrypt/cli.ini` as below:

```ini
key-type = ecdsa
elliptic-curve = secp384r1
```

Finally, you need to make sure automated renewals will succeed with a dry-run and then reload Nginx again.

```bash
certbot renew --dry-run
nginx -t && systemctl reload nginx
```

If you don't have any errors, at this point we're ready to validate everything by connecting to the server and seeing what gets negotiated.  We need to specifically validate PQC for TLS 1.3, that the server certificate is P-384, and that you can use both HTTPS w/ TCP and HTTP/3 with QUIC, which is our next section.


### Validating PQC Enforcement on the Origin

For this section we'll be running commands on our origin server targeting localhost (`127.0.0.1`) and providing the correct SNI and HTTP Host header so that we can ensure everything works correctly without adding Cloudflare into the mix yet.

There are several tests we can perform, but let's start with the one that's most revealing.

```bash
openssl s_client \
    -connect 127.0.0.1:443 \
    -servername www.example.com \
    -tls1_3 \
    -groups X25519MLKEM768 \
    -verify_hostname www.example.com \
    -verify_return_error \
    -brief </dev/null
```

With this test we're forcing TLS 1.3, we're forcing hybrid PQC key exchange, and we're going to see what certificate is returned by the server.  You'd expect to see something like the below:

```text
CONNECTION ESTABLISHED
Protocol version: TLSv1.3
Ciphersuite: TLS_AES_256_GCM_SHA384
Peer certificate: CN=example.com
Hash used: SHA384
Signature type: ecdsa_secp384r1_sha384
Verification: OK
Verified peername: www.example.com
Negotiated TLS1.3 group: X25519MLKEM768
DONE
```

If you don't see TLSv1.3 negotiated, ecdsa_secp384r1_sha384 as the TLS handshake signature type, or X25519MLKEM768 for key exchange, something is not working properly.  If all of that is true, then you know your server can negotiate hybrid PQC successfully. 

Next we'll test to ensure that the server cannot negotiate via a client trying to downgrade to classical key exchange, so the next command will explicitly try common non-PQC groups available in TLS 1.3 to see if any succeed.  We hope that this test results in a failure.

```bash
openssl s_client \
    -connect 127.0.0.1:443 \
    -servername www.example.com \
    -tls1_3 \
    -groups X25519:secp256r1:secp384r1:secp521r1:X448:ffdhe2048:ffdhe3072:ffdhe4096:ffdhe6144:ffdhe8192 \
    -verify_hostname www.example.com \
    -verify_return_error \
    -brief </dev/null
```

What you want to see here is a TLS handshake failure, generally with alert 40.

```text
SSL routines:ssl3_read_bytes:ssl/tls alert handshake failure
SSL alert number 40
```

If this succeeds, something is misconfigured and a client connecting to your origin could use non-PQC key exchange.  Since we've chosen to strictly enforce hybrid PQC, we need to correct this before proceeding.  To reiterate, because this is a negative test, we want to see a failure; a success would be a problem.

Similarly, we'll now see if TLS 1.2 is still permitted, and we expect this to fail as well.

```bash
openssl s_client \
    -connect 127.0.0.1:443 \
    -servername www.example.com \
    -tls1_2 \
    -brief </dev/null
```

This should result in a straightforward protocol rejection, which is usually alert 70.

```text
SSL routines:ssl3_read_bytes:tlsv1 alert protocol version
SSL alert number 70
```

Just as above, if this succeeds something is wrong with your configuration.  This test should fail.

Next we'll download the certificate from the server and verify it directly by examining it, to ensure that the certificate itself contains a P-384 key.

```bash
openssl s_client \
    -connect 127.0.0.1:443 \
    -servername www.example.com \
    -tls1_3 \
    -groups X25519MLKEM768 \
    </dev/null 2>/dev/null |
openssl x509 -noout -text
```

This is going to be a lot of output, but what you're looking for is the section entitled "Subject Public Key Info", which should explicitly identify the algorithm used in the certificate, something like the output below:

```text
Subject Public Key Info:
    Public Key Algorithm: id-ecPublicKey
        Public-Key: (384 bit)
        pub:
            ...
        ASN1 OID: secp384r1
        NIST CURVE: P-384
```

If this doesn't show secp384r1 / P-384, then the certificates were not properly reissued and we need to resolve that prior to proceeding.

The final test is to verify that HTTP/3 / QUIC is working properly, which to do this you'll need to ensure your installation of curl was built with HTTP/3 support, if so it will show `HTTP3` in the features list when running `curl --version`.

First, let's make sure at least one Nginx listener is on each transport by running `ss -tulnp 'sport = :443'`

Then you should get a 200 OK over HTTP/2 via `curl --http2 --resolve www.example.com:443:127.0.0.1 -I https://www.example.com/`

Finally you should get a 200 OK over HTTP/3 via `curl --http3-only --resolve www.example.com:443:127.0.0.1 -I https://www.example.com/`

A last optional step you can take is to look at the crypto logs we had configured before for Nginx, which you can check to see what incoming connections through Cloudflare to your origin server look like with `tail -f /var/log/nginx/example.com.crypto.log`

If everything checks out, the origin server is good to go and we're ready to move on to configuring Cloudflare.

### Configuring Cloudflare for Hybrid PQC

There are a few different settings we're going to verify or change in your Cloudflare dashboard.  The key thing is that you need to ensure "Full (Strict)" is enabled for communication to your origin server and that TLS 1.3 and PQC are turned on for negotiation.

Start by going to SSL/TLS -> Overview and clicking on Configure.  Before you do anything else, ensure that the Encryption Mode is set to "Full (Strict)".  This will enforce that all requests from Cloudflare to your origin server use TLS and requires your origin server to have a valid certificate signed by a trusted CA or issued by the Cloudflare Origin CA.  As we have a valid Let's Encrypt certificate and are serving PQC w/ TLS 1.3, this will ensure this is used when communicating to the origin.

If you scroll down you'll see under "Compliance requirements" an option to enable "Post-quantum hybrid", ensure that this is checked also.  This forces Cloudflare to only try PQC key exchange with your origin server via TLS 1.3, and since we're already enforcing TLS 1.3 on our origin this has the effect of enforcing hybrid PQC key exchange.  We've already verified that your origin will not allow negotiation of other methods, but this will ensure nothing else is attempted.  You can also enable "Automatic key exchange" which will improve performance by speeding up negotiation for future connections to your origin server.

Next go to SSL/TLS -> Edge Certificates

I happen to be using Advanced certificates with Total TLS enabled.

Here you want to change a few settings, the first is under Cipher Suites you want to select Modern.  I have PCI DSS selected, and unfortunately for reasons I couldn't find out, this won't allow me to change it.  But the net effect is similar.

Then set your Minimum TLS Version setting to TLS 1.3.  To set this, you need to first ensure that TLS 1.3 has been enabled.  Not required for PQC hardening, but you should also have Encrypted Client Hello enabled as well as Always Use HTTPS.

Finally, under Speed -> Settings, scroll down to Protocol Optimization and make sure "HTTP/2", "HTTP/2 to Origin", and "HTTP/3 (with QUIC)" are all enabled.  This will ensure that visitors can use HTTP/3 on the edge, and can use HTTP/2 over TCP between the edge and your origin server.

From another computer, which in my case was a MacBook, you need to ensure you have a new enough OpenSSL installed and you can verify by hitting the public edge for your domain with the following:

```bash
openssl s_client \
    -connect www.example.com:443 \
    -servername www.example.com \
    -tls1_3 \
    -groups X25519MLKEM768 \
    -verify_hostname www.example.com \
    -verify_return_error \
    -brief </dev/null
```

What you're specifically looking for is that TLS 1.3 and hybrid PQC key exchange were used, with the following in the output being relevant:

```text
Protocol version: TLSv1.3
Verification: OK
Negotiated TLS1.3 group: X25519MLKEM768
```

Then verify HTTP/3 works to the edge with `curl --http3-only -I https://www.example.com/`

If all that checks out, the next thing to do is make sure everything looks good on the origin server side from Cloudflare

### Validating Cloudflare-to-Origin PQC Negotiation

If everything works, and you had been tailing the server crypto logs from the previous section, you can go back and look to the logs to see how Cloudflare connects to your origin server.  You should see something like

```text
protocol=HTTP/2.0 tls=TLSv1.3 cipher=TLS_AES_256_GCM_SHA384 kex=X25519MLKEM768 resumed=.
```

If you aren't seeing anything in your logs, make sure you're requesting an uncached version of the page you tried to ensure Cloudflare makes a request through to the origin server.

Your web server is now using hybrid PQC key exchange, supports HTTP/3 on the edge and origin, and has valid P-384 certificates from Let's Encrypt.  There's nothing more to do right now on the web server and we can move on to SSH.

### Restoring TLS Session Resumption

During some of our first steps we disabled TLS Session Resumption in order to ensure that we would have a fresh handshake during each validation step.  For performance reasons, though, it's a good idea to have this enabled to reduce handshake overhead, particularly between Cloudflare and our origin.

To re-enable this we need to make another change to `tls.conf`

Replace the section that contains

```nginx
# Disable session resumption for now
ssl_session_tickets off;
ssl_session_cache off;
```

With 

```nginx
# Enable session resumption with automatic ticket key rotation
ssl_session_tickets on;
ssl_session_cache shared:SSL:10m;
ssl_session_timeout 10m;
```

Then validate your config and reload Nginx with `sudo nginx -t && sudo systemctl reload nginx`

We've kept `ssl_early_data off;` to prevent 0-RTT replay attacks and we are making use of a shared cache because Nginx will automatically rotate session ticket encryption keys for us across our workers by doing so.

When examining your crypto log via `sudo tail -f /var/log/nginx/example.com.crypto.log` you should now see `resumed=r` in the log entries if they made use of TLS session resumption, otherwise they'll show `resumed=.` to indicate a new session.

When it comes to TLS, that's pretty much it.  

## Updating OpenSSH

A note and warning up front:  Changing these SSH configurations could result in administrative lockout if you make a mistake. I STRONGLY advise you to maintain an active SSH session in a terminal throughout the process so that you continue to have administrative access.  Use a second terminal with a second SSH session that is not multiplexed to perform the process documented here and once we finish validating you can connect successfully, you can terminate the first session.

You can connect while explicitly disabling multiplexing by using the following options in your connect command `ssh -o ControlMaster=no -o ControlPath=none user@server`

An additional note, you should always validate the SSH server configuration with `sshd -t` before reloading the SSH service, this minimizes the likelihood of losing existing sessions due to server misconfiguration.  If available ensure you have an alternative means of administrative access like a virtual console through your hosting provider.

### Configuring OpenSSH for Hybrid PQC Key Exchange

First step is to inventory the available algorithms supported by your SSH server.  If you are running OpenSSH 10.6 (ideally) you'll have additional options, but even 10.0 will allow you to at least configure key exchange.

The following commands provide the version and valid options for key exchange (kex), cipher suites, and message authenticity checking (mac):

```bash
ssh -V
ssh -Q kex
ssh -Q cipher
ssh -Q mac
```

The key settings we'll be changing in the server's `/etc/ssh/sshd_config` file are as below

```sshconfig
# Require hybrid post-quantum key exchange
KexAlgorithms mlkem768x25519-sha256,sntrup761x25519-sha512

# Restrict symmetric encryption to 256-bit AEAD ciphers
Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com

# Restrict MAC algorithms
MACs hmac-sha2-512-etm@openssh.com,hmac-sha2-256-etm@openssh.com
```

You can also check your effective server configuration before or after reloading by running `sshd -T | grep -E '^(kexalgorithms|ciphers|macs) '`

After making the necessary configuration changes, validate the configuration and reload the server.

`sshd -t && systemctl reload ssh`

Re-establish your second session to the server by exiting and reconnecting, with `-vvv` added so you can see debug messages validating that hybrid PQC was used for key exchange.  If everything checks out we can move on to the next section.

### Migrating SSH Host Keys to Hybrid PQC
For this section you'll need OpenSSH 10.6 or later.

First up we need to figure out what host keys already exist by running `ls -l /etc/ssh/ssh_host_*`.  If your system is retaining old keys, you may have DSA keys hanging around in addition to RSA and Ed25519 keys.  We're going to replace all of these with a single hybrid PQC host key in this section, however note that this means your server will become connectable only by clients with a new enough version of OpenSSH.

Next let's figure out what key and sig algorithms are supported by your installed OpenSSH with

```bash
ssh -Q key
ssh -Q sig
```

Now we need to generate a new host key, using `mldsa44-ed25519` which is a hybrid of ML-DSA-44 and Ed25519.

```bash
ssh-keygen \
    -t mldsa44-ed25519 \
    -f /etc/ssh/ssh_host_mldsa44_ed25519_key \
    -N ''
 ```
 
Since this is a host key we're setting a blank passphrase intentionally.  Every server should generate its own unique host key.  Do not share private host keys between servers.

Obtain the new host key fingerprint so you can validate it later when reconnecting to this server using `ssh-keygen -lf /etc/ssh/ssh_host_mldsa44_ed25519_key.pub`

Now update `/etc/ssh/sshd_config` again by commenting out any other `HostKey` declarations and adding

```sshconfig
# Hybrid post-quantum host identity
HostKey /etc/ssh/ssh_host_mldsa44_ed25519_key

# Enforce hybrid post-quantum host authentication
HostKeyAlgorithms ssh-mldsa44-ed25519
```

Validate and reload with `sshd -t && systemctl reload ssh` and then validate the effective configuration with `sshd -T | grep -E '^(hostkey|hostkeyalgorithms) '`.  You should not see any other hostkeys but the single hybrid PQC hostkey.


Now test in a new session from your client, making sure to verify the presented fingerprint matches the fingerprint you previously retrieved after generating the host key and update your known_hosts file if needed.

```bash
ssh -vvv \
    -o ControlMaster=no \
    -o ControlPath=none \
    -o HostKeyAlgorithms=ssh-mldsa44-ed25519 \
    user@server
```

You're looking for both kex and host key algorithm in the debug output, something like below

```text
debug1: kex: algorithm: mlkem768x25519-sha256
debug1: kex: host key algorithm: ssh-mldsa44-ed25519
```

Let's move onto the next step if this checks out.


### Generating Hybrid PQC User Authentication Keys
For this section you'll need OpenSSH 10.6 or later.  We will begin on the computer you use to connect administratively.

Before we get started we need to verify what is supported by your OpenSSH installation by running:

```bash
ssh -V
ssh -Q key
ssh -Q sig
```

You're essentially doing the same thing we did on the server, so you're looking to see if `ssh-mldsa44-ed25519` is supported or not.  If not, you aren't running a new enough version of OpenSSH.  This was added in OpenSSH 10.6.

Next we'll generate a new user authentication keypair:

```bash
ssh-keygen \
    -t mldsa44-ed25519 \
    -a 100 \
    -f ~/.ssh/id_mldsa44_ed25519
```

Set a good passphrase here. The `-a 100` parameter increases the number of bcrypt KDF rounds that happen to protect the private key at rest using the passphrase.

Now that you have a key, we're going to ensure it's able to authenticate to each of the servers you've set up.  First you're going to get the key fingerprint by running `ssh-keygen -lf ~/.ssh/id_mldsa44_ed25519.pub` and then you'll use `ssh-copy-id` to insert it into the authorized_keys file on the server

```bash
ssh-copy-id \
    -i ~/.ssh/id_mldsa44_ed25519.pub \
    user@server
```

You can also just append the public key to the authorized_keys file manually through your existing (1st) SSH session to the server then verifying that the file has the appropriate mode set (chmod 600 for the file, 700 for the directory).

We do need to make one additional change on the server to permit hybrid PQC user authentication by setting the following in `/etc/ssh/sshd_config`

```sshconfig
# Permit hybrid PQC and retain classical Ed25519 compatibility
PubkeyAcceptedAlgorithms ssh-mldsa44-ed25519,ssh-ed25519
```

Afterwards verify the configuration and reload the server with `sshd -t && systemctl reload ssh`.

Now let's make sure you can successfully establish a new session with the new hybrid PQC keypair to the server with:

```bash
ssh -vvv \
    -o ControlMaster=no \
    -o ControlPath=none \
    -o IdentityAgent=none \
    -o IdentitiesOnly=yes \
    -o PubkeyAcceptedAlgorithms=ssh-mldsa44-ed25519 \
    -i ~/.ssh/id_mldsa44_ed25519 \
    user@server
```

You're looking in the debug output to specifically see that your new hybrid PQC keypair was offered by the client, accepted by the server, and used by the client to sign the authentication request, something like

```text
debug1: Offering public key: ... MLDSA44-ED25519 SHA256:...
debug1: Server accepts key: ... MLDSA44-ED25519 SHA256:...
debug3: sign_and_send_pubkey: signing using ssh-mldsa44-ed25519 SHA256:...
```

At this point if everything looks correct, we've made it possible to use PQC for three different functions; key establishment, host authentication, and user authentication.

If you want to strictly enforce hybrid PQC for user authentication you can change the line we previously set on the server to remove `ssh-ed25519` as an accepted algorithm for user authentication and reload again with `sshd -t && systemctl reload ssh`.

If you do this, you'd expect the line to look like `PubkeyAcceptedAlgorithms ssh-mldsa44-ed25519`

Inspect and verify the effective server configuration with `sshd -T | grep -E '^(pubkeyauthentication|pubkeyacceptedalgorithms|authenticationmethods) '`.  If everything checks out, go ahead and reconnect cleanly and once successful close other sessions, you now have a path to connect using only hybrid PQC.

### Configuring OpenSSH Clients
Now we want to enforce similar restrictions persistently from the client side by modifying your `~/.ssh/config` file.  We'll use slightly more open overall rules and then enforce tighter restrictions to use only hybrid PQC when connecting to the servers we've set up.

First, let's find out everything that's supported on your client with

```bash
ssh -V
ssh -Q kex
ssh -Q key
ssh -Q sig
ssh -Q cipher
ssh -Q mac
```

Then edit your `~/.ssh/config` file with your preferred text editor.  We're going to make a more permissive global configuration and then apply a more restrictive configuration at the host level which you can apply for each server you've already set up.

```sshconfig
# Servers enforcing hybrid post-quantum cryptography
Host server1.example.com server2.example.com
    KexAlgorithms mlkem768x25519-sha256,sntrup761x25519-sha512
    HostKeyAlgorithms ssh-mldsa44-ed25519
    PubkeyAcceptedAlgorithms ssh-mldsa44-ed25519

    Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com
    MACs hmac-sha2-512-etm@openssh.com,hmac-sha2-256-etm@openssh.com

    IdentityAgent none
    IdentityFile ~/.ssh/id_mldsa44_ed25519
    IdentitiesOnly yes

# General configuration
Host *
    KexAlgorithms ^mlkem768x25519-sha256,sntrup761x25519-sha512
    HostKeyAlgorithms ^ssh-mldsa44-ed25519
    PubkeyAcceptedAlgorithms ^ssh-mldsa44-ed25519
    WarnWeakCrypto yes
```

Importantly we're using `^` to prepend hybrid PQC options to the default lists for key exchange, host key, and user key algorithms.  This means classical cryptography is still supported in the general case.  You can also specify an SSH agent or different identity file for hosts that cannot support hybrid PQC, like in my case for GitHub currently.

Also, the order of this configuration is very important because OpenSSH uses the first obtained value for most configuration parameters, so we need to ensure that our configuration for the specific servers where we've set up hybrid PQC comes first so they'll match and connect before our general configuration that applies to all other servers.

For the servers we've set up, we're going to enforce that only hybrid PQC is utilized, only 256-bit symmetric crypto and strong MACs are utilized, and that connection is handled via our hybrid PQC user authentication keypair explicitly.

Next let's verify our effective configuration against one host server we've set up with hybrid PQC and one that we haven't, in order to verify expected compatibility.

First 

```bash
ssh -G server1.example.com | \
    grep -E '^(kexalgorithms|hostkeyalgorithms|pubkeyacceptedalgorithms|ciphers|macs|identityagent|identityfile|identitiesonly|warnweakcrypto) '
```

Then

```bash
ssh -G github.com | \
    grep -E '^(kexalgorithms|hostkeyalgorithms|pubkeyacceptedalgorithms|ciphers|macs|identityagent|identityfile|identitiesonly|warnweakcrypto) '
```

Finally, let's validate connectivity using the new persistent configuration

```bash
ssh -vvv \
    -o ControlMaster=no \
    -o ControlPath=none \
    user@server1.example.com
```

What you're looking for is that all of the proper algorithms are chosen now that we're no longer specifying them explicitly in the connect command.  Something like below

```text
debug1: kex: algorithm: mlkem768x25519-sha256
debug1: kex: host key algorithm: ssh-mldsa44-ed25519
debug1: kex: server->client cipher: chacha20-poly1305@openssh.com MAC: <implicit> compression: none
debug1: kex: client->server cipher: chacha20-poly1305@openssh.com MAC: <implicit> compression: none
debug3: sign_and_send_pubkey: signing using ssh-mldsa44-ed25519 SHA256:...
```

Then we need to make sure GitHub still works with `ssh -T git@github.com`.

If everything checks out, we're ready to move on to performing explicit positive and negative tests to verify enforcement, just like we did for our web server.

### Validating PQC Enforcement and Authentication

For these tests we'll be explicitly bypassing the persistent client configuration we just set up in the last section in order to verify the server's enforcement policy.  We do this by adding `-F /dev/null` to our SSH connection command, which will read in an empty configuration.  This ensures we're testing server-side enforcement instead of client-side restrictions.

The first test is to verify that hybrid PQC works for all three functions: key exchange, host authentication, and user authentication.

```bash
ssh -vvv \
    -F /dev/null \
    -o ControlMaster=no \
    -o ControlPath=none \
    -o KexAlgorithms=mlkem768x25519-sha256,sntrup761x25519-sha512 \
    -o HostKeyAlgorithms=ssh-mldsa44-ed25519 \
    -o PubkeyAcceptedAlgorithms=ssh-mldsa44-ed25519 \
    -o IdentityAgent=none \
    -o IdentitiesOnly=yes \
    -i ~/.ssh/id_mldsa44_ed25519 \
    user@server
```

We would expect each function to be expressed in the debug output like below

```text
debug1: kex: algorithm: mlkem768x25519-sha256
debug1: kex: host key algorithm: ssh-mldsa44-ed25519
debug1: kex: server->client cipher: chacha20-poly1305@openssh.com MAC: <implicit> compression: none
debug1: kex: client->server cipher: chacha20-poly1305@openssh.com MAC: <implicit> compression: none
debug3: sign_and_send_pubkey: signing using ssh-mldsa44-ed25519 SHA256:...
```

If this gets you to a successfully authenticated session, you know that hybrid PQC works.  Now we just need to verify that not using hybrid PQC will fail.

First we'll try to force classical key establishment by setting our accepted key exchange algorithms to a list of the common classical kex algorithms.

```bash
ssh -vvv \
    -F /dev/null \
    -o ControlMaster=no \
    -o ControlPath=none \
    -o KexAlgorithms=curve25519-sha256,curve25519-sha256@libssh.org,ecdh-sha2-nistp256,ecdh-sha2-nistp384,ecdh-sha2-nistp521,diffie-hellman-group14-sha256,diffie-hellman-group16-sha512,diffie-hellman-group18-sha512,diffie-hellman-group-exchange-sha256 \
    -o HostKeyAlgorithms=ssh-mldsa44-ed25519 \
    user@server
```

You're expecting this to fail, specifically with an error about not being able to negotiate key exchange.  Something like below

```text
Unable to negotiate with ... port 22: no matching key exchange method found. Their offer: mlkem768x25519-sha256,sntrup761x25519-sha512
```

Next we're going to use classical host authentication explicitly, hoping that this also fails.  While we haven't yet cleaned up the old host keys, they should no longer be configured or offered by the server.

```bash
ssh -vvv \
    -F /dev/null \
    -o ControlMaster=no \
    -o ControlPath=none \
    -o KexAlgorithms=mlkem768x25519-sha256,sntrup761x25519-sha512 \
    -o HostKeyAlgorithms=ssh-ed25519,ecdsa-sha2-nistp256,ecdsa-sha2-nistp384,ecdsa-sha2-nistp521,rsa-sha2-256,rsa-sha2-512 \
    user@server
```

This should fail with not finding a matching host key, something like

```text
Unable to negotiate with ... port 22: no matching host key type found. Their offer: ssh-mldsa44-ed25519
```

Finally, we're going to ensure that using your old Ed25519 SSH keypair doesn't work anymore on the server.  This test will only fail if you made the optional change to enforce hybrid PQC user authentication.  If you kept ed25519 supported, this will succeed.

```bash
ssh -vvv \
    -F /dev/null \
    -o ControlMaster=no \
    -o ControlPath=none \
    -o KexAlgorithms=mlkem768x25519-sha256,sntrup761x25519-sha512 \
    -o HostKeyAlgorithms=ssh-mldsa44-ed25519 \
    -o PubkeyAcceptedAlgorithms=ssh-ed25519 \
    -o PreferredAuthentications=publickey \
    -o IdentityAgent=none \
    -o IdentitiesOnly=yes \
    -i ~/.ssh/id_ed25519 \
    user@server
```

This should fail, even though the key is still in the server's `authorized_keys` file, because if you had made the optional change previously, the server is configured to no longer allow users to present classical keypairs for user authentication.  The error should say `Permission denied (publickey).`  For this test to be meaningful the Ed25519 key you provide has to be listed in `authorized_keys`, if you already cleaned that up this test would fail even if your server configuration is not enforcing hybrid PQC.

While you may also be enforcing public key auth in your server config and should be, we set `PreferredAuthentications=publickey` in the connection command to explicitly remove the possibility of falling back to a password.

If you require multiple authentication methods, also check the debug output for partial authentication success, as this would indicate that the classical key was accepted even though the overall authentication attempt failed.  For instance, on my servers I require both the key and the password to authenticate, so this test will fail regardless for me.

You can also check the server logs immediately after to look for rejections as another way to verify that classical authentication is no longer accepted using `journalctl -u ssh --since "5 minutes ago" --no-pager` on the servers.

Finally on the server we do one additional validation step, and then we can clean up any remaining old host keys.

```bash
sshd -T | grep -E '^(kexalgorithms|hostkeyalgorithms|hostkey|pubkeyacceptedalgorithms|ciphers|macs|authenticationmethods) '
```

This should result in output like below

```text
kexalgorithms mlkem768x25519-sha256,sntrup761x25519-sha512
hostkeyalgorithms ssh-mldsa44-ed25519
hostkey /etc/ssh/ssh_host_mldsa44_ed25519_key
pubkeyacceptedalgorithms ssh-mldsa44-ed25519
ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com
macs hmac-sha2-512-etm@openssh.com,hmac-sha2-256-etm@openssh.com
```

Then let's do the cleanup.  We'll start by seeing what host keys are listed other than the hybrid PQC one we created earlier.

```bash
find /etc/ssh -maxdepth 1 -type f \
    -name 'ssh_host_*' \
    ! -name 'ssh_host_mldsa44_ed25519_key' \
    ! -name 'ssh_host_mldsa44_ed25519_key.pub' \
    -print
```

If that list looks okay, we'll go ahead and delete them

```bash
find /etc/ssh -maxdepth 1 -type f \
    -name 'ssh_host_*' \
    ! -name 'ssh_host_mldsa44_ed25519_key' \
    ! -name 'ssh_host_mldsa44_ed25519_key.pub' \
    -delete
```

Finally, validate config and reload the server one last time `sshd -t && systemctl reload ssh` and then verify only your hybrid PQC keys remain with `ls -l /etc/ssh/ssh_host_*`

Once that's done reconnect one last time, your persistent client config should choose the right user authentication key to present and otherwise align with what the server is configured to enforce and you should cleanly be able to establish a new session.  If you're able to establish that new session, you can now safely close all SSH sessions.

## Updating OpenPGP

I've been using GnuPG for a very long time, however it does not (currently) support RFC9980 that adds PQC support for OpenPGP.  I'm not going to get into the wider drama surrounding that, but suffice to say that you need additional software that will work alongside GnuPG that supports RFC9980, which is what brings us to [Sequoia-PGP](https://sequoia-pgp.org/).

### Installing Sequoia-PGP

Since I'm on a MacBook, it's fairly straightforward to install with Homebrew

`brew install sequoia-sq`

I also have an Arch Linux laptop I set up by running `sudo pacman -S sequoia-sq`.  On Debian, for the servers it's available by running `sudo apt install sq`.

Once you've got it installed, you can verify the version by running `sq version`.  On my MacBook I get the following output

```text
sq 1.5.1
using sequoia-openpgp 2.5.0
with cryptographic backend OpenSSL 4.1.0
```

Now let's find out what cipher suites are available to us by running `sq key generate --help`. On my MacBook I get a few possible hybrid PQC options like `mlkem1024-x448` and `mlkem768-x25519` for encryption and `mldsa65-ed25519` and `mldsa87-ed448` for signing and as the basis for complete cipher suites.

As I discussed earlier in the article, I have a list of algorithms I prefer in order to always use the highest security variants possible, so as we continue I'm going to use ML-DSA-87 + Ed448 and ML-KEM-1024 + X448.

You've successfully installed Sequoia-PGP.

### Generating a Hybrid PQC OpenPGP Identity

For this section we're creating a NEW OpenPGP identity, as a v6 certificate, not updating your existing identity.  Unlike SSH, we're explicitly retaining our classical identities in addition to the new hybrid PQC identity to allow anyone who needs to use OpenPGP to correspond with us to have options based on their own system limitations.

You can choose differently, but what I chose and what these instructions will set up is described in the table below

| Key     | Capability         | Algorithm          |
|:--------|:-------------------|:-------------------|
| Primary | Certification (C)  | ML-DSA-87 + Ed448  |
| Subkey  | Signing (S)        | ML-DSA-87 + Ed448  |
| Subkey  | Encryption (E)     | ML-KEM-1024 + X448 |
| Subkey  | Authentication (A) | ML-DSA-87 + Ed448  |


The following command will generate your new identity with a single userid (you can add others later), the algorithms we've chosen, and a revocation certificate for you to back up.  The new identity will be a personal identity (`--own-key`) with a five-year initial expiration period.  By making this key a personal identity, it establishes local authentication and trusted-introducer status within Sequoia's trust model which is similar to ultimate trust in the GnuPG trust model.

```bash
umask 077
sq key generate \
    --own-key \
    --userid "Example User <user@example.com>" \
    --profile rfc9580 \
    --cipher-suite mldsa87-ed448 \
    --signing-algorithm mldsa87-ed448 \
    --encryption-algorithm mlkem1024-x448 \
    --can-sign \
    --can-authenticate \
    --can-encrypt universal \
    --expiration 5y \
    --output pqc-secret.pgp \
    --rev-cert pqc-revocation.pgp
```

Choose a very good passphrase.


Once generated, we should inspect the new identity to ensure it matches our expectations by running `sq inspect pqc-secret.pgp`.  We're looking specifically to ensure that the new identity is:

* Version 6 OpenPGP certificate (e.g. RFC9580)
* ML-DSA-87 + Ed448 certification primary key
* ML-DSA-87 + Ed448 signing subkey
* ML-KEM-1024 + X448 encryption subkey
* ML-DSA-87 + Ed448 authentication subkey
* Our primary user id and any additional user ids are present
* Expiration is set to our five-year target
* The secret key is indicated as password-protected

Now before we can do much else here, we need to extract the public certificate from our private certificate.  This is one operation I really don't like in Sequoia-PGP because the command looks alarming and frankly I think it is bad UX.  Despite the alarming name, what this is doing is stripping secret key material from the supplied file and writing the remaining public certificate to the output you specify.

```bash
sq key delete \
    --cert-file pqc-secret.pgp \
    --output pqc.cert
```

You can now inspect this to verify it doesn't contain any of the secret keys with `sq inspect pqc.cert`.

Now we need to import this into the Sequoia-PGP keystore, which is similar to how GnuPG has a keyring, however these are distinct, and doing operations on your Sequoia-PGP keystore has no impact on your existing GnuPG keyring.

```bash
sq key import pqc-secret.pgp
```

Finally, we can verify this succeeded by seeing the new identity in the key list.

```bash
sq key list
```

Now we should protect the key material and back it up to a password-protected and encrypted external drive of some kind, which we will update again as we continue.

`chmod 600 pqc-secret.pgp pqc-revocation.pgp`

Next we're going to use our existing classical identities to cross-sign/cross-certify the new hybrid PQC identity.

### Cross-Certifying Existing and New OpenPGP Identities

#### 1. Why cross-certification matters

You may not be familiar with cross-certification or cross-signing.  While neither GnuPG nor Sequoia-PGP automatically treat cross-certification of an identity as a way to validate trust, it's very important that you maintain continuity of your cryptographic identity as a baseline for preservation of established trust.  Cross-certifying is more than just signing your new key with your old key, you are publicly cryptographically verifying that you retain control of both identities and that your new identity is a continuation of your existing identities.

In my case, my oldest identity is an RSA-8192 certificate I originally created in 2014, which has 168 third-party certifications from more than 50 distinct keys.  While my Ed25519 identity I created in 2021 doesn't have any third-party certifications, it fits within my overall identity strategy by being cross-certified to both the new hybrid PQC identity and my older RSA identity.  That's over a decade of history where I've changed employers, attended keysigning events, and had other people verify my identity in person and sign my key that I don't want to just abandon.

#### 2. What cross-certification establishes

When cross-certifying, you are using each of your identities to certify the user IDs on your other identities, specifically in my case I want to sign my RSA identity and my Ed25519 identity with my new hybrid PQC identity, and I want to use both my RSA identity and Ed25519 identity to sign my new hybrid PQC identity.  

By doing so, this provides public cryptographically verifiable evidence that the respective key holders attest to the association between those keys and user IDs as the same identity.  It does not independently and conclusively prove that they belong to the same person, but it's very strong evidence supporting the conclusion that they may.  In my case, my signed public keysigning policy document, which references each of the specific identities, further establishes that relationship in a verifiable way.

This helps to preserve the value of the Web of Trust in OpenPGP by providing someone who has previously authenticated your identity a pathway to evaluate your new identity without starting from scratch.  In other words, my friends who've since moved away that had previously signed my RSA identity can use it to verify directly that my new hybrid PQC identity is valid.

#### 3. Certification vs Trust

One thing to keep in mind is that cross-certification only establishes an assertion that a particular public key belongs to the identity represented by a user ID. In the case that the prior identity that is cross-certifying was previously certified as such by a third-party, this further increases the value of cross-certifying.  This also helps somewhat from a validity and authentication standpoint for the new identity.  What it does not do is carry over any of the trusts within either the GnuPG or Sequoia-PGP trust models that may have been applied to the older identity.

While both GnuPG and Sequoia-PGP support transitive trust evaluation, ordinary cross-certifications do not automatically propagate identity validity and trust across certificates without appropriate introducer trust.  There is a fun thing we'll use more in a bit provided in Sequoia-PGP, which is `sq pki path` for explicitly viewing and validating certification paths.

Another limitation to call out here, which is why we'll be doing most of this in Sequoia-PGP, is that older implementations of OpenPGP may not support or understand version 6 certificates or hybrid PQC signatures.  Additionally, nothing we're doing here will retroactively make existing signatures quantum resistant, they still are classical signatures and some on my key are quite old (SHA-1 even).

#### 4. Performing Bidirectional Cross-Certification

First up, we need to inventory our identities in GnuPG and Sequoia-PGP that we'll be working with

```bash
gpg --list-secret-keys --with-fingerprint
sq key list
```

For convenience to avoid typing a lot of key fingerprints, we can define these as shell environment variables for reuse.

```bash
export RSA_FPR="YOUR_RSA_FINGERPRINT"
export ECC_FPR="YOUR_ED25519_FINGERPRINT"
export PQC_FPR="YOUR_HYBRID_PQC_FINGERPRINT"
```

Now we need to get the complete certificates from GnuPG exported so we can import them into Sequoia-PGP.  This section assumes your certificates are easily exportable rather than residing on a hardware token.

```bash
umask 077

gpg --armor \
    --export-options no-export-clean,no-export-minimal \
    --output rsa-public.asc \
    --export "$RSA_FPR"

gpg --armor \
    --export-options no-export-clean,no-export-minimal \
    --output ecc-public.asc \
    --export "$ECC_FPR"
```

We also need the secret primary key for each of these certificates as well.

```bash
gpg --output rsa-primary-secret.pgp \
    --export-secret-keys "${RSA_FPR}!"

gpg --output ecc-primary-secret.pgp \
    --export-secret-keys "${ECC_FPR}!"
```

Before we import them, we should inspect them as files using Sequoia-PGP to make sure they can be parsed successfully.

```bash
sq inspect rsa-primary-secret.pgp
sq inspect ecc-primary-secret.pgp
```

If that works out, then we can now import the public and secret key portions of the older identities into the Sequoia-PGP keystore and certificate store.  One additional difference from the GnuPG keyring is that Sequoia-PGP maintains a separate store for public certificates from secret key material.


```bash
sq cert import rsa-public.asc
sq cert import ecc-public.asc

sq key import rsa-primary-secret.pgp
sq key import ecc-primary-secret.pgp
```

Once imported, we should be able to see them when we list keys and certificates available in Sequoia-PGP

```bash
sq key list
sq cert list
```

Now we're ready to start cross-certifying, doing all of the operations within Sequoia-PGP.  For this we'll be using `sq pki vouch add` instead of `sq pki link add`, because the former creates publicly exportable certifications that third-parties can verify with our public keys.

Start by certifying your new hybrid PQC identity with the existing ECC identity

```bash
sq pki vouch add \
    --certifier "$ECC_FPR" \
    --cert "$PQC_FPR" \
    --all \
    --expiration never
```

Then we'll certify in the opposite direction

```bash
sq pki vouch add \
    --certifier "$PQC_FPR" \
    --cert "$ECC_FPR" \
    --all \
    --expiration never
```

Then we'll do this again for the RSA identity cross-certifying our new hybrid PQC identity

```bash
sq pki vouch add \
    --certifier "$RSA_FPR" \
    --cert "$PQC_FPR" \
    --all \
    --expiration never
```

Certifying in the opposite direction

```bash
sq pki vouch add \
    --certifier "$PQC_FPR" \
    --cert "$RSA_FPR" \
    --all \
    --expiration never
```

You can use `--userid-by-email` instead of `--all` in any of the commands above to certify only specific userids.  You may want to do this if you'd like to avoid certifying historical email addresses that should not receive new certification.  If there are multiple userids you want to certify individually, you'll need to repeat these commands for each userid.  You should review the userids on each identity before performing cross-certification so you know which option to choose.

Personally, and as noted in my keysigning policy, I consider certifications persistent, revocable attestations, and so they should not automatically expire.  If you feel differently, you may not want to use `--expiration never`.

Now that we've done this, we can validate the certificate paths between these identities.

```bash
sq pki path "$ECC_FPR" "$PQC_FPR" \
    --userid-by-email user@example.com

sq pki path "$PQC_FPR" "$ECC_FPR" \
    --userid-by-email user@example.com

sq pki path "$RSA_FPR" "$PQC_FPR" \
    --userid-by-email user@example.com

sq pki path "$PQC_FPR" "$RSA_FPR" \
    --userid-by-email user@example.com
```

This should show clear cross-certification paths, but you can also demonstrate an explicit path through the ECC identity if you had previously cross-certified it (like I had).  Note that Sequoia-PGP evaluates trust as well as signature validity when validating paths, so it may report insufficient trust depth even though the certification relationships are valid.

```bash
sq pki path "$RSA_FPR" "$ECC_FPR" "$PQC_FPR" \
    --userid-by-email user@example.com
```

You should also review the full certifications on each identity.

```bash
sq inspect --certifications --cert "$RSA_FPR"
sq inspect --certifications --cert "$ECC_FPR"
sq inspect --certifications --cert "$PQC_FPR"
```

Now export the public certificates of the cross-signed identities

```bash
sq cert export --cert "$RSA_FPR" > rsa-crosssigned.asc
sq cert export --cert "$ECC_FPR" > ecc-crosssigned.asc
sq cert export --cert "$PQC_FPR" > pqc-crosssigned.asc
```

For those identities that I had previously, I also ran a keyring merge operation which ensures that all of the historical certifications are preserved from the original exports.

```bash
sq keyring merge \
    rsa-public.asc \
    rsa-crosssigned.asc \
    > rsa-final.asc

sq keyring merge \
    ecc-public.asc \
    ecc-crosssigned.asc \
    > ecc-final.asc
```

Now inspect the files of those you've exported to ensure they look correct.

```bash
sq inspect --certifications rsa-final.asc
sq inspect --certifications ecc-final.asc
sq inspect --certifications pqc-crosssigned.asc
```

Now is a good time to update your backups again.  You'll need to first export the now cross-certified hybrid PQC secret key.

```bash
sq key export \
    --cert "$PQC_FPR" \
    --output pqc-backup.pgp

chmod 600 pqc-backup.pgp
```

Then back up `pqc-backup.pgp` to the password-protected, encrypted backup device you previously used.

You should also ensure you delete the secret key exports of your classical identities, as these were only needed temporarily to import them into the Sequoia-PGP keystore.  Note that deleting these files does not remove them from the keystore, and that means your system now has two persistent copies of the secret keys.  `rm -f rsa-primary-secret.pgp ecc-primary-secret.pgp`


### Configuring Sequoia-PGP

Now that we've created our new hybrid PQC identity and cross-certified it we need to ensure that Sequoia-PGP is configured to persistently choose the right options without needing to explicitly provide them when running commands.

* Use hybrid PQC by default for signing
* Include our own hybrid PQC identity as the recipient when encrypting messages
* Prefer the RFC9580 profile for encryption
* Default to our preferred hybrid PQC cipher suite when generating new keys
* Use our hybrid PQC identity for future certifications

We'll start by inventorying how Sequoia-PGP is configured by default and finding out where the configuration is stored on your system.

```bash
sq config inspect paths
sq config get
```

If there is no config file present, you can generate one from the built-in template into a file by running `sq config template --output config.toml` and moving the file into the configuration directory previously identified.  If there's already a config file present, edit that one.

You want to set your config to something like the below

```toml
[encrypt]
for-self = ["YOUR_HYBRID_PQC_FINGERPRINT"]
profile = "rfc9580"

[sign]
signer-self = ["YOUR_HYBRID_PQC_FINGERPRINT"]

[key.generate]
cipher-suite = "mldsa87-ed448"
profile = "rfc9580"
expiration = "5y"

[pki.vouch]
certifier-self = ["YOUR_HYBRID_PQC_FINGERPRINT"]
expiration = "never"
```

These settings allow us to use `--signer-self`, `--for-self`, and `--certifier-self` without explicitly specifying the fingerprint of our hybrid PQC identity each time.

Then validate the effective configuration took by running the following

```bash
sq config get encrypt
sq config get sign
sq config get key.generate
sq config get pki.vouch
```

If you're curious, you can also look at the underlying cryptographic policy by running `sq config inspect policy`, but we should leave this unchanged to retain compatibility with our historical certifications and identities.


### Validating Hybrid PQC Signing and Encryption

Now we just need to verify functionality, and we'll do that by creating a simple test file and then signing it, verifying it, encrypting it, and decrypting it.   Let's make the file `echo "Hybrid post-quantum OpenPGP validation" > test.txt`

Now we'll do a detached signature with the test file.

```bash
sq sign \
    --signer-self \
    --signature-file test.txt.sig \
    test.txt
```

You should be prompted for the passphrase protecting your key to complete the signature.  Then you should inspect the signature to verify that it looks correct, specifically that it's signed with ML-DSA-87 + Ed448 and has an issuer fingerprint that matches our hybrid PQC signing subkey and not the certification primary key.

```bash
sq inspect test.txt.sig
sq packet dump test.txt.sig
```

Next we'll verify what we just signed

```bash
sq verify \
    --signature-file test.txt.sig \
    test.txt
```

Then verify explicitly using the exported public certificate to demonstrate how someone else could verify our signature

```bash
sq verify \
    --signer-file pqc-crosssigned.asc \
    --signature-file test.txt.sig \
    test.txt
```

Both of these commands should report one authenticated signature and terminate with an exit status of zero.

Next we'll encrypt the test file

```bash
sq encrypt \
    --for-self \
    --without-signature \
    --output test.txt.pgp \
    test.txt
```

Just as before we will inspect the encrypted output to verify that it looks correct, specifically that it was encrypted with ML-KEM-1024 + X448 and the recipient fingerprint matches our hybrid PQC encryption subkey. 

```bash
sq inspect test.txt.pgp
sq packet dump test.txt.pgp
```

Now we decrypt the file, which should automatically use the appropriate key and prompt for the passphrase as needed.

```bash
sq decrypt \
    --output test-decrypted.txt \
    test.txt.pgp
```

Then we'll make sure the files match exactly. `cmp test.txt test-decrypted.txt && echo "Decryption successful: files are identical"`


If all of this succeeds, your configuration is working, and your new hybrid PQC identity is working, now we just need to clean up the test files we created previously with `rm -f test.txt test.txt.sig test.txt.pgp test-decrypted.txt`

### Publishing Updated Public Keys

I'm not going to go into super deep detail, but I updated [my keysigning policy](https://keypolicy.tristor.ro), and then updated the public certificates I am distributing from my website both on the keysigning policy page and on [my about page](https://tristor.ro/about/).

The first step is to take the public certificates we previously exported and put them somewhere on our website they can be downloaded, and sign something which documents the cross-certification relationship.  In my case, I used my keysigning policy text file to state the cross-certifications as well as my about page.  I did this in part because my keysigning policy is published with a detached digital signature that can be verified, and I've signed it specifically with my new hybrid PQC key.

There's not much more to say in this section, but I'll quickly demonstrate how you can acquire my policy, my hybrid PQC public certificate, and verify the signature.

First download [my text policy](https://keypolicy.tristor.ro/policy.txt) and [the detached signature produced by my hybrid PQC identity](https://keypolicy.tristor.ro/policy.txt.pqc.sig).  Next download [my public hybrid PQC certificate](https://keypolicy.tristor.ro/key/tristor-mldsa87-ed448.asc).

With all three files in the same directory you can run the following to verify the signature on the policy document

```bash
sq verify \
    --signer-file tristor-mldsa87-ed448.asc \
    --signature-file policy.txt.pqc.sig \
    policy.txt
```

This verifies that the policy was signed by the supplied certificate, but you should independently authenticate the certificate itself, which is where the cross-certifications we established earlier become useful.

At this point you've finished working with OpenPGP.

## Remaining PQC Steps

We've concluded what we can, however during our initial assessment we identified several things which still require changes in order to utilize PQC.  It's important we keep an eye on new developments to implement PQC for these remaining items as soon as it is feasible.

* TLS Certificate Authentication
  - Let's Encrypt is expecting to support issuing MTCs (Merkle Tree Certificates) with PQC signatures [sometime in February or March 2027](https://letsencrypt.org/2026/12/03/crypto-algorithms)
  - We also need Cloudflare to adopt support for MTCs on origins, which they expect to do [no later than the end of 2027](https://blog.cloudflare.com/project-quantum-leap).
* Git and GitHub
  - GitHub currently doesn't support using PQC or hybrid keys for SSH user authentication.  We are continuing to use my existing Ed25519 keypair until this changes.
  - GitHub also does not support PQC for OpenPGP commit signing, so I'm continuing to sign commits with my Ed25519 OpenPGP identity.
* Tailscale and WireGuard
  - Updating to Tailscale 1.106 provides us some coverage for PQC but it's incomplete because Tailscale relies on WireGuard.  
  - WireGuard v2 is expected to support PQC but does not yet have a defined release date.
* Hardware Security Tokens
  - My existing YubiKey 5C devices are not capable of supporting PQC.  Yubico is working on hardware PQC support.
  - I reached out to Yubico support and they do have an active beta program, but no stated release date.
* 1Password
  - I was previously using 1Password as my SSH agent, but it does not support SSH user authentication using hybrid PQC keypairs.  There's no announced date for when support will be available.
* Network Time Security (NTS)
  - I migrated from unauthenticated NTP to using authenticated NTS with Chrony as part of overall system hardening, however there is not yet support in Chrony for PQC key establishment for NTS.  It's unknown when this will become available.


The reason I'm enumerating some of these remaining items is to point out that PQC migration is not a binary action, it's something that requires constant awareness as new developments arise so that you can continue to migrate services that rely on cryptography to use PQC or hybrid PQC.


## Other Improvements

While I was doing all of this work to migrate to hybrid PQC, I took the opportunity to resolve quite a few other things about my server configuration, my website, and generally modernize things and ensure it works properly.  I'm just going to concisely mention a few of those.

* Migrated from `systemd-timesyncd` to Chrony to implement NTS authenticated time service using three independent NTS providers (Cloudflare, Netnod, TimeNL)
* Firewall hardening and migrating from `ufw` to using Firewalld with the `nftables` backend.
  - Continued my restrictive outbound policy in addition to inbound.
  - Reviewed and minimized inbound rules
  - Aligned DigitalOcean's cloud firewall policy with my host-level firewall.
* Operating System modernization
  - Obviously we upgraded to Debian 14 "Forky"
  - Modernized the `apt` configuration to use deb822 style and require HTTPS for package repository endpoints
  - Updated the CPU microcode on one of my physical servers to patch a number of hardware flaws
  - Modernized kernel network tuning now that both servers are on kernel 7.3.x
  - Set up `etckeeper` to do configuration change tracking.
* Inventoried and verified primary and backup hardware security tokens
* Modernized my keysigning policy and its publication process is now driven by a Makefile
* Upgraded Hugo and addressed theme compatibility issues with layout overrides
  - Also fixed my photo gallery to work correctly with Hugo even though it's separately generated by `fgallery`
  - Fixed my resume generation to use a new lua template to generate output ready for Hugo instead of manually fixing it.
  - Added cache-busting improvements for specific static assets

There's still several things that I noted are not functioning well on my website due to a bit of neglect on my part.  For one, I know that Commento.io was shut down in December 2025 or January 2026 without any official notice and I was relying on it to provide comments on my posts after I migrated off Disqus some time back.  Unfortunately I haven't yet had the time to evaluate alternatives and implement one of them.

# Conclusion

This was a pretty long post, much longer than I usually write.  So I'm going to summarize here that we followed the guidelines from [the NSA advisory](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) by following the Inventory, Assess, Implement three-step-process, and then performing validation as you go.  While there's no need to panic, there's obviously a need for us to act with urgency and so many of the things we rely on already support PQC or hybrid PQC, there's no reason to wait.

This post makes it clear that it's entirely feasible to have substantial PQC adoption today, not next year, but right now using free, open-source, commodity software.  While there are still some missing pieces, you can make huge strides with only a little bit of effort.  I managed to do everything on my personal systems in a few hours across two evenings.  Writing this post took much longer than actually doing all the necessary changes.

You don't need to wait until classical cryptography is known to be broken to start the migration process to use PQC.  Everything is there to begin now, and by the end of 2027 I am hoping almost everything in my list that was remaining will become achievable.

I hope this was helpful.  As comments are currently broken on my blog, you are welcome to email me with [my new hybrid PQC certificate](https://keypolicy.tristor.ro/key/tristor-mldsa87-ed448.asc) to encrypt your message if you have any thoughts you want to share.

