Security of anything (regardless Cyber or Physical) needs to be looked at in Layers 

# Basic Protection that EVERYONE must do 

## Layer 1 - Personal Accounts 

The simplest way to keep your accounts safe is this:
- Use unique passwords for each account 
- Enable 2FA (two-factor-authentication)

### Ideology 
Over time, a lot of PID (Personal IDentifiers) are leaked. Sites like [HaveIbeenPwned](https://haveibeenpwned.com/) helps people to search through data dumps for compromised emails, passwords, usernames. At any point of time, one should always *assume that your user ID and passwords* are already *compromised* - hence it setting unique passwords and 2FA will protect your user accounts.

With regards to unique passwords, the best tool one can use for this is to get a Password Manager. 
There are various password managers available, but I personally recommend "ENPASS" because I can choose to save my backups without cloud. Also recommended ... "BITWARDEN" (https://bitwarden.com/twit). 


## Layer 2 - Software 

Patch, Patch, PATCH
Keep your OS and Software updated at all times for crying out loud 

The first thing that ALL hackers do prior to an attack is reconnaissance. This involve scanning the target's network for vulnerable products or products with known vulnerabilities. Patching prevents most of the attacks. 


## Layer 3 - Habits  

Do not talk to strangers 
Do not give people your passwords/otp
Do not give people your credit cards information 
Beware of people impersonating your friends on Facebook & WhatsApp 
... etc.

Use payment platforms (like PayPal) instead of credit card information. It is easy to steal credit card information and use them elsewhere, but technically-challenging to steal PayPal transaction information and use them in other places. Otherwise, just get temporary/virtual credit card numbers (DASH by Singtel).

----

# Advanced Protection 

## Network Layer 

### Secure your Wi-Fi 
Easier said than done, but here is a site which lists all the things that you can do:
https://heimdalsecurity.com/blog/home-wireless-network-security/

That said, the sections you need to ignore are as follows:
	- "Hiding your Wi-Fi" network - this is not a good security practice anymore
	- "Install a VPN solution" - most VPN solutions are not what you think they are. I am referring to 99% of the VPN you can find on Play Store/App Store. So ignore this until you have enough knowledge on this topic. 
	
### Scan your network for Vulnerabilities 

Do it like a hacker
https://owasp.org/www-community/Vulnerability_Scanning_Tools

Details ... Pending ...

## Software Layer 

As above, keep your software patched. 
Download only secure software. 

Do not use Remote Desktop solutions on systems that should be secure.


### Honeypots 
A honeypot in Cybersecurity, refers to "setting a trap for hackers to pick up on". Basically, you put a virtual drive or file for the hacker to steal, and when he/she does do so, you will be notified. One can extend this to trap the hacker and log all his activities. Sometimes honeypots can be active viruses or trojans too, although the ethics of this is... questionable. Remember, I do not teach you how to revenge-hack.

Example:
Canary Tools - https://canary.tools/
Honeypots - https://github.com/paralax/awesome-honeypots


## OS Layer 

### Anti-Virus 
Anti-Virus are so yesterday, but you still need them. For the most part, having Windows Defender enabled is good enough. 

### Harden your Operating System 
Disable services in your Windows / Linux / Mac OS, so that the attack surface is smaller.

Details … pending … 


## Human Layer

Keep yourself updated on the latest tech news 
* Security Now Podcast - https://www.grc.com/securitynow.htm
* One stop cybersecurity news - https://thehackernews.com/

# Bonus: Actually hack your own network (a.k.a PEN TESTING)

https://nmap.org/
https://www.zaproxy.org/

Details ... pending ... 