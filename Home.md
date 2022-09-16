Welcome to the galley-grub-frontend wiki!

This repo is the frontend portion of my JS w/ Rails API backend project following the same requirements from my bootcamp time with Flatiron where we learned JavaScript along with ES6 syntax, as well as how to utilize the three pillars of front end web development:
>- Manipulating the Document Object Model (DOM)
>- Recognizing JS events
>- Communication with a server/backend



Referring to my corresponding [backend wiki](https://github.com/wizbeck21/galley-grub-backend/wiki), I had the idea of building a POS system/digital cash register for taking orders for the Krusty Krab restaurant from the *Spongebob Squarepants* show. The user story is as follows:
- Primarily Upgrading a manual entry cash register to a POS representation of the Krusty Krab's galley grub menu, for speedy order taking by employees.
- Help to digitize sales for Mr. Krabs to track his money 💰. For this, I thought Mr.Krabs might want to see his top 5 biggest orders of all time somewhere on the system viewport, so he can brag about all the money he has made from those 5 best customers.
- More features ideas as they come to fruition.

I plan to implement some fun little events that happen when you confirm/place an order using the system, and adding a reminiscent theme from the show, and get as much frontend practice that I can for this project.
- font
- ambience/aesthetics
- background
- fun colors


Below is my fleshed out base UI design for the webpage layout I will build to accommodate said POS system:

> Items are organized by category, entrees taking the larger portion of the view, with sides and drinks towards the bottom in smaller sections divided vertically underneath the entrees section. The right side of the view, will have a current order status and list the items currently in the order.
>
>Since I currently don't have users or customer tables/models on the backend, I was planning to use localStorage object in client's browser to store the order_id if the order hasn't been completed. This way if they leave the page/site, the order_id will be stored, and when they navigate back, can be retrieved via a fetch request on initial load, to reload their previous order before continuing.

![galley-grub-ui-sketch drawio](https://user-images.githubusercontent.com/74019873/190551952-382a5414-1b48-4dce-ba75-3217b7e663c0.png)

note: Help button might be a stretch feature at this point, just a random idea, that popped into my head while fleshing out the UI design ⛑️ 
