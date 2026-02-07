Crack the Gate 1

AUTHOR: YAHAYA MEDDY

Description
We’re in the middle of an investigation. One of our persons of interest, ctf player, is believed to be hiding sensitive data inside a restricted web portal. We’ve uncovered the email address he uses to log in: ctf-player@picoctf.org. Unfortunately, we don’t know the password, and the usual guessing techniques haven’t worked. But something feels off... it’s almost like the developer left a secret way in. Can you figure it out?
Additional details will be available after launching your challenge instance.

Challenge Category: Web Exploitation
Difficulty: Easy

This challenge begins with a login page, and we are provided with an email. So the inital approach was trying generic passwords such as: 1234, qwerty, etc...

<img width="4112" height="2658" alt="image" src="https://github.com/user-attachments/assets/23f161fb-5ae7-4dd6-8d01-bb708675e376" />

After this failed. The next approach was inspecting the browser code (by right click and inspect page)

Under the elements section, the contents were expanded.
<img width="2056" height="1329" alt="image" src="https://github.com/user-attachments/assets/a89e9628-79c2-4e26-8143-46045b784aa4" />

This is a code which was provided. 
<!-- ABGR: Wnpx - grzcbenel olcnff: hfr urnqre "K-Qri-Npprff: lrf" -->

This code was ROT13 where this converter was used: https://rot13.com
Where converted becomes: <!-- NOTE: Jack - temporary bypass: use header "X-Dev-Access: yes" -->

Enter a incorrect password and try to login in. Initally, I tried to go to inspect, switch to network, as this is where the password processing happens.
<img width="1642" height="1182" alt="image" src="https://github.com/user-attachments/assets/d069eea0-3eb0-4ca7-b407-4815beabd394" />

I tried to use the HTML link on the console and added the X-Dev-Access: yes here however it would return with a pending Promise without any results.

Then I use the curl function, added the X-Dev-Access line here on pasted it to my terminal
<img width="2056" height="1329" alt="image" src="https://github.com/user-attachments/assets/1e24f770-23c3-4e16-8b41-c00f52934f6a" />

As a result was able to discover the flag as: picoCTF{brut4_f0rc4_3e21b3a3}


v

