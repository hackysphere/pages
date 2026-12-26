---
title: "releasing shorty"
description: "a very lightweight link shortener"
pubDate: 2026-12-26
tags: ["software", "opensource"]
---

<small>~finally posting after a year, wow~</small>

For the past year, I have been using [Shlink](https://getshlink.org) as my link shortener. It works well, but it is very large with features I don't need (IP geolocation, link tagging, etc.) and has to be managed through an external webpage that runs a bit slow sometimes and is somewhat unintuitive for me (link deletion is a bit convoluted sometimes). Since this didn't seem like too big of a project, I decided to create my own link shortener. Also, this could double as a way to finally take the time to learn Go!

## introducing shorty
shorty is a single-executable lightweight link shortener written in Go. It supports multiple domains, which can be internationalized (like つ.net). Everything is managed through a single page without any Javascript. It supports link expiry times and link usage limits as well.

shorty is intended to be very lightweight and quick to load on slow networks, as that has been the biggest problem when I used Shlink. This does cause a small issue in which all dates and times must be in UTC, as HTML's datetime input doesn't have an option to send a timezone in a form.

shorty is also portable, as it is compiled into a single static executable (one of the cool features of Go). If you use Docker, a small 7MB container is also available.

## comparison
While the readme on the project lists some alternatives, it doesn't really say how they differ. Here's some other shorteners you should check out depending on your use case:
- [Shlink](https://getshlink.org): If you need any sort of IP tracking, geolocation, multi-user management, tagging, or advanced link control/management, Shlink will probably be the only option for you. It is a bit large, though.
- [chhoto-url](https://chhoto.link/): Supports adding notes to links, OIDC login, and use as a public link shortener service. Written in Rust and also very small (5MB container), but doesn't seem to have any binaries available.

## go check it out!!
shorty and its documentation is available at [the github repo](https://github.com/hackysphere/shorty)

shorty is open source software, licensed under MIT

no AI was used during development
