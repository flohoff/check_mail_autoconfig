# check_mail_autoconfig

Icinga/Nagios check for mail client autoconfiguration of a domain.

Needs Perl with Net::DNS, LWP::UserAgent (+ LWP::Protocol::https), XML::LibXML.

## Usage

```
check_mail_autoconfig -d DOMAIN [-r LIST] [-w LIST] [-n NS] [-t SEC] [-v]
```

| Option | Meaning |
|---|---|
| `-d`, `--domain` | Domain to check (required) |
| `-r`, `--require` | Items that must exist, comma separated. Failure = CRITICAL |
| `-w`, `--want` | Items that should exist, comma separated. Failure = WARNING |
| `-n`, `--nameserver` | Resolver to use (default: system) |
| `-t`, `--timeout` | DNS/HTTP timeout in seconds (default 10) |
| `-v`, `--verbose` | Also list passed items |
| `-h`, `--help` | Usage |

At least one of `-r` / `-w` is required. `-r` wins if an item is in both.
Both options can be repeated.

## Items

| Item | What is tested |
|---|---|
| `autoconfig` | `https://autoconfig.DOMAIN/mail/config-v1.1.xml` |
| `wellknown` | `https://DOMAIN/.well-known/autoconfig/mail/config-v1.1.xml` |
| `autodiscover` | `https://autodiscover.DOMAIN/autodiscover/autodiscover.xml` answers 200/401/403/405 |
| `srv-imap`, `srv-imaps` | `_imap._tcp`, `_imaps._tcp` SRV |
| `srv-pop3`, `srv-pop3s` | `_pop3._tcp`, `_pop3s._tcp` SRV |
| `srv-submission`, `srv-submissions` | `_submission._tcp`, `_submissions._tcp` SRV |
| `srv-autodiscover` | `_autodiscover._tcp` SRV |
| `srv-all` | the six RFC 6186 SRV items above |
| `all` | every item |

### XML checks (`autoconfig`, `wellknown`)

- HTTPS fetch with certificate verification
- Falls back to plain HTTP: found there = WARNING (http only)
- Valid XML with `clientConfig` root
- At least one `incomingServer` and one `outgoingServer`
- If `emailProvider/domain` is given, it must match DOMAIN (or `*`), else WARNING

### SRV checks

- Record exists
- Target `.` (service explicitly unavailable) counts as missing
- Every target resolves to A/AAAA

## Which client uses what

Client behaviour varies by version; this is a rough guide.

| Item | Used by |
|---|---|
| `autoconfig`, `wellknown` | Thunderbird, Thunderbird for Android / K-9 Mail, Evolution, KMail, Delta Chat |
| `autodiscover`, `srv-autodiscover` | Outlook (desktop/mobile), Exchange ActiveSync clients, Thunderbird (Exchange), KMail, Delta Chat |
| `srv-imap(s)`, `srv-pop3(s)`, `srv-submission(s)` | Apple Mail (macOS/iOS), other RFC 6186 clients. Not used by Thunderbird or Outlook |

Lookup order, as far as known:

- Thunderbird: ISP database, then `autoconfig.DOMAIN`, then `DOMAIN/.well-known`, then MX based lookup, then guessing hostnames
- Outlook: `DOMAIN/autodiscover`, then `autodiscover.DOMAIN`, then `_autodiscover._tcp` SRV
- Apple Mail: RFC 6186 SRV, then guessing

### Elements in `config-v1.1.xml`

| Element | Meaning |
|---|---|
| `emailProvider/domain` | Domains the config applies to |
| `emailProvider/displayName` | Shown to the user |
| `incomingServer type="imap\|pop3"` | Incoming account; Thunderbird takes the first usable one |
| `outgoingServer type="smtp"` | Outgoing account |
| `hostname`, `port` | Server address |
| `socketType` | `SSL`, `STARTTLS` or `plain` |
| `authentication` | e.g. `password-cleartext`, `password-encrypted`, `OAuth2` |
| `username` | Login name, `%EMAILADDRESS%`, `%EMAILLOCALPART%` |

The check only verifies that the `clientConfig` root, one `incomingServer` and one `outgoingServer` exist, not the values inside.

## Output and exit codes

```
CRITICAL - dom.ain: 3/8 mail autoconfig checks ok - autoconfig: ...; srv-imap: ...|ok=3;;;0;8
```

Exit 0 OK, 1 WARNING, 2 CRITICAL, 3 UNKNOWN (bad options). Perfdata: `ok=N;;;0;TOTAL`.

## Example

```
check_mail_autoconfig -d dom.ain -r autoconfig,srv-imaps,srv-submission -w wellknown,srv-submissions
```
