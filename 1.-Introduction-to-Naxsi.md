# What is Naxsi?

Naxsi means [Nginx](http://nginx.org/) Anti [XSS](https://owasp.org/www-community/attacks/xss/) & [SQL Injection](https://owasp.org/www-community/attacks/SQL_Injection). 

Technically, it is a third party nginx module, available as a package for
many UNIX-like platforms and windows (statically compilation only). 
This module, by default, reads a small subset of simple (and readable)
rules containing 99% of known patterns involved in website vulnerabilities.
For example, `<`, `|` or `drop` are not supposed to be part of a URI.

Being very simple, those patterns may match legitimate queries, it is
the Naxsi's administrator duty to add specific rules that will whitelist
legitimate behaviours. The administrator can either add whitelists manually
by analyzing nginx's error log, or (recommended) start the project with an
intensive auto-learning phase that will automatically generate whitelisting
rules regarding a website's behaviour.

In short, Naxsi behaves like a DROP-by-default firewall, the only task
is to add required ACCEPT rules for the target website to work properly.

## Why is it different?

Contrary to most Web Application Firewalls, Naxsi doesn't rely on a
signature base like an antivirus, and thus cannot be circumvented by an
"unknown" attack pattern.
Naxsi is [Free software](https://www.gnu.org/licenses/gpl.html) (as in freedom)
and free (as in free beer) to use.

## What does it run on?
Naxsi should be compatible with any nginx version.

It depends on `libpcre` for its regexp support, and is reported to work great on NetBSD, FreeBSD, OpenBSD, Debian, Ubuntu and CentOS.

## Why using this repository

*The original project is (unofficially) abandoned*, but you can ask for support here or in the original repo, as i'm willing to keep the project working as last remaining developer.

## Brief introduction to the Naxsi components

Naxsi is splitted in various configuration files that should be configured based on what it is going to protect.

Once compiled dynamically compiled, you will have a shared library which will need to be loaded by nginx by adding an entry to the `nginx.conf` file.

```nginx
load_module /usr/lib/nginx/modules/ngx_http_naxsi_module.so;
```

The other files to include are splitted in rules, whitelists and the configuration for each nginx locations.

### Rules

A rule is a simple line starting with `MainRule` or `BasicRule`, which describes what to block or allow, based on the active configuration, for example:

```nginx
MainRule id:20000002 "s:$UWA:8" "str:.sql" "mz:URL" "msg:file access to .sql";
BasicRule id:20000002 "s:$UWA:8" "str:.sql" "mz:URL" "msg:file access to .sql";
```

### Whitelists

A whitelist rule instead starts like a rule using `MainRule` or `BasicRule`, but contains the keyword `wl:`, for example:

```nginx
MainRule wl:1000,1009,1315 "mz:$BODY_VAR:_wp_http_referer";
BasicRule wl:1000,1009,1315 "mz:$BODY_VAR:_wp_http_referer";
```

### Naxsi location configuration

To instruct naxsi to block (or allow) requests to go through, you need to define where is enable, what is the blocking mode and the scores that a certain request has to reach to be blocked or allowed to be forwarded to the web application behind the Web Application Firewall.

Example of configuration:

```nginx
location / {
	SecRulesEnabled;
	DeniedUrl "/RequestDenied";
	CheckRule "$SQL >= 8" BLOCK;
	CheckRule "$RFI >= 8" BLOCK;
	CheckRule "$TRAVERSAL >= 4" BLOCK;
	CheckRule "$XSS >= 8" BLOCK;

	root /usr/www/html/;
	index index.html index.htm;
}
location /RequestDenied {
	internal;
	return 403;
}
```

