# GraphQL Information Disclosure via 403 Bypass

## Introduction

Hi, my name is Ayman.

This is my first public security write-up, so I apologize for any mistakes. In this report, I'll explain the methodology I followed during an authorized security assessment that led me to discover a GraphQL information disclosure vulnerability.

For confidentiality reasons, the target has been anonymized as:

`target.org`

---

## Scope

The scope was large, so I started by running my reconnaissance framework while performing manual testing in parallel.

The framework starts with subdomain enumeration using **Subfinder**:

```bash
subfinder -d target.org -all -o all.txt
```

Then I filtered the results by HTTP status code using **httpx**.

While the framework was running, I manually inspected the target, but nothing particularly interesting appeared.

---

## Using Shodan

I decided to change my approach and searched Shodan using the following query:

```text
ssl.cert.subject.CN:"target.org"
```

The search returned a large number of results.

After filtering by page title, one result immediately caught my attention.

The title was:

```
target Dashboard
```

---

## Directory Fuzzing

Opening the IP showed an empty page.

I started fuzzing directories using **ffuf**:

```bash
ffuf -u http://IP/FUZZ -w mywordlist.txt -mc 200,403 -s
```

The scan returned:

```
/admin  -> 403 Forbidden
```

I continued fuzzing inside `/admin`, but no additional endpoints were discovered.

---

## 403 Bypass

Next, I attempted several common 403 bypass techniques without success.

Finally, I used the tool:

```bash
./bypass-403.sh http://IP admin/
```

Fortunately, one payload worked.

The tool returned:

```
200 -> X-Forwarded-For: 127.0.0.1:80
```

At that moment, I thought I had successfully bypassed the restriction.

However, opening the dashboard still displayed no useful information.

It appeared that the application required authentication and was likely built using a frontend framework such as React.

---

## JavaScript Analysis

After taking a short break, I continued by loading the `/admin` endpoint through Burp Suite using the successful bypass header.

I collected all available JavaScript files and began reviewing them manually.

During the analysis, I discovered an authentication token.

Unfortunately, it appeared to be expired.

While continuing to inspect the JavaScript code, I discovered a GraphQL endpoint:

```
/v2/api/graphql
```

---

## GraphQL Enumeration

I attempted GraphQL introspection using Burp Suite with the **InQL** extension.

The schema revealed several interesting queries, including one related to users.

However, sending the request returned:

```
401 Unauthorized
```

---

## Token Reuse

I remembered the authentication token I had discovered earlier.

Although I initially assumed it was expired, I decided to test it against the GraphQL endpoint.

Surprisingly, it worked.

The server returned user information, including email addresses.

This demonstrated an **information disclosure vulnerability**, where sensitive data could be accessed using an exposed token discovered in publicly accessible JavaScript resources.

---

## Impact

The vulnerability allowed retrieval of sensitive user information through the GraphQL API.

Potential exposed information included:

- User email addresses
- Internal user records
- Other GraphQL objects depending on available queries

The impact depends on the privileges associated with the exposed token.

---

## Tools Used

- Subfinder
- httpx
- Shodan
- ffuf
- Burp Suite Professional
- InQL
- bypass-403

---

## Skills Demonstrated

- Reconnaissance
- Asset Discovery
- Shodan Enumeration
- Directory Fuzzing
- 403 Bypass Techniques
- JavaScript Analysis
- GraphQL Enumeration
- Burp Suite Professional
- Responsible Disclosure

---

## Timeline

1. Reconnaissance
2. Shodan Enumeration
3. Directory Fuzzing
4. 403 Bypass
5. JavaScript Analysis
6. GraphQL Discovery
7. Token Reuse
8. Information Disclosure

---

## Disclaimer

This write-up describes a vulnerability discovered during an **authorized security assessment**.

Sensitive information has been anonymized, and no confidential data belonging to the target organization is disclosed.

---
Thank you for reading!

If you have any feedback or suggestions, feel free to open an issue or contact me through GitHub.
