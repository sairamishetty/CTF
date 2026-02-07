Cookie Monster Secret Recipe

AUTHOR: BRHANE GIDAY AND PRINCE NIYONSHUTI N.
Description

Cookie Monster has hidden his top-secret cookie recipe somewhere on his website. As an aspiring cookie detective, your mission is to uncover this delectable secret. Can you outsmart Cookie Monster and find the hidden recipe?
You can access the Cookie Monster here and good luck

Challenge Category: Web Exploitation
Challenge difficulty: Easy

Reached a login page with no user authentication, intially assumption is it might not be relevant to the question.
<img width="2056" height="1329" alt="image" src="https://github.com/user-attachments/assets/0fdfe7d1-4847-4db5-a5dc-f97cdad94a9e" />

Tried a mock account using Cookie Monster as username and a common cookie such as Snickerdoodle as password
"
Access Denied

Cookie Monster says: 'Me no need password. Me just need cookies!'

Hint: Have you checked your cookies lately?

Go back "

This pushed with the clue that it is in cookies, which was opened and found secret_recipe and value under the cookies
<img width="2056" height="1329" alt="image" src="https://github.com/user-attachments/assets/ffea432d-abb7-4eb5-b27d-6bf9bdd3ba11" />

Need to decode the value and presumed it was base64 due to the %.
https://www.base64decode.org

Used a online decoder to find out the code was: picoCTF{c00k1e_m0nster_l0ves_c00kies_B3AD94C2}
