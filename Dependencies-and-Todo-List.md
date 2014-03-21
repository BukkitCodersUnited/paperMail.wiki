### Dependencies

1.0.0.7 and above softdepends on vault if you want to use the MailCosts or Send Money options with an economy plugin. If no economy is detected but MailCosts is still on, Papermail will default to a Gold Ingot barter system.

### To do

1. Make barter item configurable instead of permanently set as GOLD_INGOT.
2. Create the ability to read from a language.yml to support multiple languages
3. Create a letterpaper dispenser sign that charges GOLD_INGOTS or money for letterpaper.
4. Change the Recipient Interface to SignGUI if possible
5. Hook into GlobalMarket so you will only need one mailbox
6. Create some kind of new mail notification system
7. Make it that it doesn't take a command to create a chestbox (Chest on a fencepost)
8. Create a command and permission to send money with command. Possible protocolib dependency for this as well? (Use sign GUI to get amount)