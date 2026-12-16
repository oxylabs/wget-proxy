# How to Use Wget With Proxy

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=wget-proxy&utm_campaign=banner&groupid=877)

<a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=wget-proxy&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=wget-proxy&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=wget-proxy&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>

[<img src="https://img.shields.io/static/v1?label=&message=wget&color=brightgreen" />](https://github.com/topics/wget)

- [What is a Wget proxy?](#what-is-a-wget-proxy)
- [How to install Wget](#how-to-install-wget)
- [Running Wget](#running-wget)
- [Downloading a single file](#downloading-a-single-file)
- [Changing the User-Agent](#changing-the-user-agent)
- [Downloading multiple files](#downloading-multiple-files)
- [Extracting links from a webpage](#extracting-links-from-a-webpage)
- [Using proxies with Wget](#using-proxies-with-wget)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

Wget is a popular command-line utility that can download files from the web. It’s part of the GNU Project and, as a result, commonly bundled with numerous Linux distributions.

This article will provide you with an overview of this utility.

For a detailed explanation, see our [blog post](https://oxylabs.io/blog/wget-proxy?utm_source=github&utm_medium=referral&utm_content=wget-proxy&groupid=877).

## What is a Wget proxy?

Wget is the GNU command-line downloader, and a Wget proxy is a proxy server it routes its requests
through. Wget has no dedicated `--proxy` flag: it reads the `http_proxy`, `https_proxy` and
`no_proxy` environment variables, or the same keys from a `.wgetrc` file, and `use_proxy=yes`
switches the behaviour on.

That gives you three levels of control — exported variables for a shell session, `-e` options for a
single command, and `.wgetrc` for every invocation on the machine. This guide covers installing
Wget, the download flags worth knowing, and then pointing it at
[Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=wget-proxy&groupid=877) or [Datacenter Proxies](https://oxylabs.io/products/datacenter-proxies?utm_source=github&utm_medium=referral&utm_content=wget-proxy&groupid=877) with credentials.

## How to install Wget

Wget can be downloaded from the [official GNU channel](https://www.gnu.org/software/wget/) and installed manually.

To install Wget on Ubuntu/Debian, open the terminal and run the following command:

```shell
sudo apt-get install wget
```

To install Wget on CentOS/RHEL, open the terminal and run the following command:

```shell
yum install wget
```

If you’re using macOS, we highly recommend using the [Homebrew](https://brew.sh/) package manager. Open the terminal and run the following command:

```shell
brew install wget
```

If you’re using Windows, [Chocolatey](https://chocolatey.org/) package manager is a good choice. When using Chocolatey, run the following command from the command line or PowerShell:

```powershell
choco install wget
```

Lastly, to verify the installation of Wget, run the following command:

```shell
wget --version
```

## Running Wget

Open the terminal and enter the following:

```
wget -h
```

This will list all the options used with the Wget command grouped in categories, such as Startup, Logging, Download, etc.

### Downloading a single file

To download a single file, run Wget and type in the complete URL of the file:

```
wget https://ftp.gnu.org/gnu/wget/wget2-2.0.0.tar.lz
```

![](https://images.prismic.io/oxylabs-sm/ZGI5NGQ5ZjctMWZkNS00YjliLWFlMTYtNWQ4ZGI5MDE5Yjk2_wget_single_file.png?auto=compress,format&rect=0,0,1115,402&w=1115&h=402&fm=webp&q=75)

### Changing the User-Agent

To identify the User-Agent used by Wget, request this URL:

```shell
wget https://httpbin.org/user-agent
```

This command will download a file named user-agent without any extension. To view the contents of this file, use the `cat` command:

```shell
~$ cat user-agent
{
  "user-agent": "wget/1.21.2"
}
```

The default User-Agent can be modified using the --header option:

```shell
wget --header "user-agent: DESIRED USER AGENT" URL-OF-FILE
```

The following example should clarify it further:

```shell
~$ wget  --header "user-agent: Mozilla/5.0 (Macintosh)" https://httpbin.org/user-agent
~$ cat user-agent
{
  "user-agent": "Mozilla/5.0 (Macintosh)"
}
```

### Downloading multiple files

The following command will download files from all three URLs:

```
~$ wget http://example.com/file1.zip http://example.com/file2.zip http://example.com/file3.zip
```

**The second method** is to write all the URLs in a file and use the `-i` or `--input-file` option:

```
~$ wget --input-file=urls.txt
~$ wget -i urls.txt
```

### Extracting links from a webpage

You can supply a URL that contains the links to the files:

```shell
~$ wget --input-file=https://ftp.gnu.org/gnu/wget
```

To download all files with a `.sig` extension, use the following command:

```shell
~$ wget --recursive --no-parent --no-directories --no-clobber --accept=sig --input-file=https://ftp.gnu.org/gnu/wget
```

## Using proxies with Wget

The first method uses command line switches to specify the proxy server and authentication details.

First, check your current IP address. Run Wget in quiet mode and redirect the output to the terminal instead of downloading the file:

```shell
~$ wget --quiet --output-document=- https://ip.oxylabs.io/location
# OR
~$ wget -q -O - https://ip.oxylabs.io/location
```

To use a proxy that doesn’t require authentication, use two `-e` or two `--execute` switches:

```shell
~$ wget -q -O- -e use_proxy=yes -e http_proxy=12.13.14.15:1234 https://ip.oxylabs.io/location
```
Output:
```json
{"ip":"104.200.141.20","providers":{"dbip":{"country":"US","asn":"AS46562","org_name":"Performive LLC","city":"New York","zip_code":"","time_zone":"","meta":"\u003ca href='https://db-ip.com'\u003eIP Geolocation by DB-IP\u003c/a\u003e"},"ip2location":{"country":"US","asn":"","org_name":"","city":"New York City","zip_code":"10011","time_zone":"-05:00","meta":"This site or product includes IP2Location LITE data available from \u003ca href=\"https://lite.ip2location.com\"\u003ehttps://lite.ip2location.com\u003c/a\u003e."},"ipinfo":{"country":"US","asn":"AS46562","org_name":"Performive LLC","city":"","zip_code":"","time_zone":"","meta":"\u003cp\u003eIP address data powered by \u003ca href=\"https://ipinfo.io\" \u003eIPinfo\u003c/a\u003e\u003c/p\u003e"},"maxmind":{"country":"US","asn":"AS46562","org_name":"PERFORMIVE","city":"","zip_code":"","time_zone":"-06:00","meta":"This product includes GeoLite2 Data created by MaxMind, available from https://www.maxmind.com."}}}
```

If the proxy server requires user authentication, set the proxy username by using the` --proxy-user` switch. Similarly, set the proxy password using the` --proxy-password` switch:

```shell
~$ wget -q -O- -e use_proxy=yes -e http_proxy=12.13.14.15:1234  --proxy-user=your_username --proxy-password=your_password https://ip.oxylabs.io/location
```

**The second method** is to use the .wgetrc configuration file.

In the ~/.wgetrc file, enter the following lines:

```shell
use_proxy = on
http_proxy = http://12.13.14.15:1234
```

If you also need to set user authentication for the proxy, modify the file as follows:

```shell
use_proxy = on
http_proxy = http://your_username:your_password@12.13.14.15:1234
```

As of now, every time Wget runs, it’ll use the specified proxy.

```shell
$ wget -q -O- https://ip.oxylabs.io
# Prints IP of the proxy server
```

If you wish to learn more about wget, see our [blog post](https://oxylabs.io/blog/wget-proxy?utm_source=github&utm_medium=referral&utm_content=wget-proxy&groupid=877).

## Practical use cases

| Use case | What it shows |
| --- | --- |
| Downloading one file | A single `wget` call, and where the output lands |
| Setting a User-Agent | The `--user-agent` flag on a request |
| Downloading many files | `-i` with a list of URLs, and recursive download flags |
| Extracting links | Pulling the links out of a fetched page from the command line |
| Proxy on one command | `-e use_proxy=yes` with `http_proxy` and `https_proxy` set inline |
| Proxy for every command | The same values written into `.wgetrc` or exported as variables |

## Why choose Oxylabs?

- **One of the largest proxy pools on the market:** 175M+ residential IPs across 195 countries, with country, city, state, ZIP, ASN and coordinate-level targeting.
- **Protocols you already use:** HTTP, HTTPS and SOCKS5, authenticated with a username and password or by whitelisting your IP.
- **Stability you can plan around:** an average 99.9% uptime, with 24/7 system maintenance by in-house engineers.
- **Ethically sourced:** the residential pool is built from informed, consenting participants, and Oxylabs is a founding member of the Ethical Web Data Collection Initiative.
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### How do I use a proxy for just one Wget command?

Pass the settings inline with `-e`, for example `wget -e use_proxy=yes -e http_proxy=http://USER:PASS@HOST:PORT <url>`. Nothing persists afterwards, which is what makes this the safe form to test with.

### How do I make the proxy permanent?

Put `use_proxy=on`, `http_proxy=` and `https_proxy=` into `~/.wgetrc`. Every Wget run on that account then uses it until you remove the lines.

### How do I exclude a host from the proxy?

Set `no_proxy` to a comma-separated list of hosts or domains. Wget contacts those directly even while the proxy variables are set.

### Does Wget run JavaScript?

No. Wget retrieves exactly what the server returns, so a page assembled in the browser arrives nearly empty. For those pages either drive a real browser or let [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=wget-proxy&groupid=877) render the page and hand back finished HTML.

### My password has an `@` in it and the proxy fails — why?

Because `@` separates the credentials from the host in a proxy URL. URL-encode it as `%40`, or use Wget's `--proxy-user` and `--proxy-password` options instead of inlining credentials.

## Learn more

- [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=wget-proxy&groupid=877) — managed fetching, rendering and parsing, and its [documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=wget-proxy&groupid=877)
- [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=wget-proxy&groupid=877) and [Datacenter Proxies](https://oxylabs.io/products/datacenter-proxies?utm_source=github&utm_medium=referral&utm_content=wget-proxy&groupid=877)
- [How to use Wget with a proxy](https://oxylabs.io/blog/wget-proxy?utm_source=github&utm_medium=referral&utm_content=wget-proxy&groupid=877) — the full write-up
- [Proxy integration guides](https://github.com/oxylabs/proxy-integrations) — the same setup in other tools and languages
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=wget-proxy&groupid=877)
- [Web scraping tutorials](https://github.com/oxylabs/web-scraping-tutorials) — the full index of Oxylabs tutorial repositories

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=wget-proxy&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
