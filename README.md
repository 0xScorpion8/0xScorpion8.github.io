# 0xScorpion8 | Red Team Portfolio

Personal portfolio of **Sarah Alaaeldin (0xScorpion8)**: web application and network penetration testing, CTF writeups and bug bounty.

**Live site:** https://0xscorpion8.github.io

## What is on the site

- **About and skills:** focus areas, training and the tools I work with
- **Toolkit:** Nmap, Burp Suite, Metasploit, sqlmap, Kali Linux, Wireshark, hashcat, hydra, netcat, plus scripting and techniques
- **Tools I build:** a multi-threaded port scanner in Python and a system information script in Bash, hosted in [Security-Toolkit](https://github.com/0xScorpion8/Security-Toolkit)
- **Certifications and training:** CRTA, TryHackMe paths, CCNA course track, CEH v14 course, ITI Ethical Hacking and more, with a certification roadmap
- **Writeups:** lab and CTF walkthroughs from Hack The Box, TryHackMe and INE labs (eJPT and eWPT), published on [Medium](https://medium.com/@sarahalaaeldin00)
- **Contact:** links to my professional profiles

## Features

- Searchable writeups with filters by platform
- Animated hero with a typing line, scroll reveal, scroll progress bar and active navigation
- Responsive layout for desktop and mobile
- Respects the `prefers-reduced-motion` setting, so animations are turned off when the visitor asks for less motion
- Accessible markup: semantic sections, keyboard focus styles and labelled controls
- Content Security Policy that blocks external scripts and requests
- Search input is never written into the page, so it is not an injection surface

## Tech

A single static `index.html` with plain HTML, CSS and JavaScript. There is no framework and no build step. The logo is embedded in the file, and the only external resource is Google Fonts, which falls back to system fonts if it fails to load. Hosted on GitHub Pages.

## Structure

```
.
├── index.html   the whole site
└── README.md
```

## Run locally

Open `index.html` in a browser. No server or installation is needed.

## Author

Sarah Alaaeldin | [GitHub](https://github.com/0xScorpion8) | [Medium](https://medium.com/@sarahalaaeldin00) | [LinkedIn](https://www.linkedin.com/in/sarah-alaaeldin-861b82204/)
