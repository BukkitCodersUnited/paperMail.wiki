[Previous Page](https://github.com/BukkitCodersUnited/paperMail/wiki/Permissions)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Config.yml Configuration&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Next Page](https://github.com/BukkitCodersUnited/paperMail/wiki/Dependencies-and-Todo-List)

### Configuration
general:

  EnableTextMail: true     // Allow the use of Text mail messages with /papermail sendtext

  EnableItemMail: true      // Allow the use of Item Mailing

  EnableEnderchest: true     // Allow access to Enderchest from ItemMail GUI

  EnableMailCosts: false     // Enable costs to send texts and Item Mails

  EnablePerItemCosts: false     // Enable Costs per item instead of per mail instance

  EnableSendMoney: false    //Enable the Ability to send Money through the PaperMail GUI

  CostToText: 0.0    // Cost to send Text mail messages with /papermail sendtext

  SendItemCost: 0.0   // Cost to send an item(or PerItemCost if PerItemCosts is enabled)

  MailWindowRows: 3   // Size of the mail window

  DefaultBoxRows: 4   // Size of the default inbox which is accessed by left clicking the sign

  EnderChestRequirementID: 368  // Item ID of the Item type which is used to open your enderchest from within the ItemMail GUI.

  EnderChestRequirementDV: 0  // Durability value of the item which is used to open your enderchest from within the ItemMail GUI.

  CurrencyItemID: 266  // Item ID of the Item type which is used as currency when using the default economy

  MailItemID: 339   // Item ID of the Item type which is used to create item mails

  MailItemDV: 1     // Durability value of the Item which is used to create item mails

  BankNoteID: 339   // Item ID of the Item type which is used to create Bank Note Items

  MailItemName: Letter paper  // Name of the Item which is used to create item mails

messages:

  inbox-full-send: The mailbox of %recipient% is full, the items have been sent back to you.  // Message displayed when recipients mailbox is full - deprecated

  ingredient-missing: You are missing %item% to create a new letter.   // Message displayed when missing ingredients to create Letter Paper Item.

[Previous Page](https://github.com/BukkitCodersUnited/paperMail/wiki/Permissions)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Config.yml Configuration&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Next Page](https://github.com/BukkitCodersUnited/paperMail/wiki/Dependencies-and-Todo-List)
