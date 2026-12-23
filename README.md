# Arab country domains and Arabic-script domain extensions, December 2026

54 rows, one per top-level domain (extension): the 22 two-letter country extensions of the Arab League's members, and all 32 extensions in Arabic script that were in the DNS root on 22 December 2026.

Collected by the team of ArabyHost, a web host and domain seller for Egypt and the Arab world: https://arabyhost.com/en/

The same data as a readable table, with what it means for someone choosing a domain:

- English: https://arabyhost.com/en/guides/arab-country-domains/
- Arabic: https://arabyhost.com/guides/arab-country-domains/

## Free API

The 37 extensions of the 22 Arab countries as JSON. No key, no sign-up, and browsers may call it from any site:

```sh
curl https://arabyhost.com/api/v1/arab-domains.json
curl https://arabyhost.com/api/v1/arab-domains/eg.json
```

- Documentation, with every field and examples in curl, JavaScript, Python and PHP: https://arabyhost.com/en/arab-domains-api/ ([Arabic](https://arabyhost.com/arab-domains-api/))
- OpenAPI description: https://arabyhost.com/openapi/arab-domains.json

## Columns

| Column | Meaning |
|---|---|
| tld | The extension as it is written in DNS (Arabic-script ones start with `xn--`) |
| unicode | The extension as people read it |
| kind | Country or generic, and the script it is written in |
| country | For a country extension, the country; for a generic one, the country of the organization that runs it, as IANA gives it |
| registry | The organization that runs it, as IANA writes it |
| website | The registry's registration page, when IANA lists one |
| whois_server | The WHOIS server IANA lists; empty when none is listed |
| rdap_url | The RDAP address IANA lists; empty when none is listed |
| name_servers | Number of authoritative name servers |
| name_servers_with_ipv6 | How many of them have an IPv6 address |
| dnssec | Whether the root zone holds a DS record for it |
| dnssec_validates | For signed ones: whether a public validating resolver accepted its answers on the day |
| dnssec_algorithm | Signing algorithm number(s) in the DS record |
| iana_updated | The date IANA last changed the record |

## Method

1. The list of extensions comes from IANA's file `tlds-alpha-by-domain.txt` of 22 December 2026.
2. Every row was read from the extension's page in IANA's root zone database, https://www.iana.org/domains/root/db
3. The DS record and the name servers of every extension were asked for again from two public resolvers, 1.1.1.1 and 8.8.8.8. Both agreed with IANA for all 54.

One finding to read with its date: the signatures of the Arabic-script extension of Jordan (`xn--mgbayh7gpa`) had expired on 19 December 2026, so validating resolvers returned an error for the extension's own records on the day of the check.

The facts change. Check the registry's own site before you decide where to register a name.

## License

Creative Commons Attribution 4.0 International. Credit: ArabyHost, https://arabyhost.com/en/guides/arab-country-domains/

## Cite

ArabyHost (2026). *Arab country domains and Arabic-script domain extensions*. Zenodo. https://doi.org/10.5281/zenodo.25543657
