# Basic setup
It's very easy to configure and start your own bot, all you need is to follow the steps below.

1. Visit https://discord.com/developers/applications.
2. Press that button and type name for your application.  
![image](https://user-images.githubusercontent.com/10144091/173367499-57c4f82f-f4f9-490d-8925-e0684e49f5ba.png)  
3. ![image](https://user-images.githubusercontent.com/10144091/173367630-a0067c68-0614-4429-9a12-1f90453f0b93.png)  
4. ![image](https://user-images.githubusercontent.com/10144091/173367816-336b00d2-9882-4cf3-8e89-b431bd215d63.png)  
5. Be sure to toggle all stuff needed for bot to work.  
![image](https://user-images.githubusercontent.com/10144091/173368199-30b0d0a0-2636-41e1-bd79-2158276346af.png)  
6. ![image](https://user-images.githubusercontent.com/10144091/173368411-72bec341-b464-47eb-b68c-10be87849a89.png)  
7. Copy generated token and insert it in `token` property inside `<YOUR_MINECRAFT_PATH>/config/f2d/settings.conf` file.
8. Copy `id`'s of the required text channels using `Copy ID` (make sure that Discord's **Developer Mode** is enabled) and insert them in `channel` property and specify the categories. Example: `channels { "1057728340607377609"=[DEATHS,ADVANCEMENTS] }`  
![image](https://user-images.githubusercontent.com/10144091/173369542-7f65dc8f-f9f6-40ff-b0a5-922aba81d31f.png)  
9. Invite your bot using https://discordtickets.app/invite-url-generator/.

# Webhooks
## Automatic creation
The mod will attempt to automatically create required webhooks for channels that have `GAME_CHAT` category.
## Manual creation
You might want to see nice messages like this one.  
![image](https://user-images.githubusercontent.com/10144091/173370418-1eac9739-efa7-4e47-b652-19b4979362c2.png)  
To do that we need to use webhooks, just follow these steps:  
1. Open server (guild) settings and navigate to `Integrations` page and then press `New Webhook` button.  
![image](https://user-images.githubusercontent.com/10144091/173370978-4bb6d534-c13c-4195-94d9-356c7be5b57f.png)
2. Once you created a webhook you need to choose a chat text channel (same with one in the config) and give it a name.  
After this press on `Copy Webhook URL` button.  
![image](https://user-images.githubusercontent.com/10144091/173371610-ffdbf887-6c82-4c98-8629-3c338a6110a2.png)
3. Paste link somewhere so you can edit it, it should look like `https://canary.discord.com/api/webhooks/935906841974353921/Qx0dxXlS12VQn90IdlxsN1sU5NvRQMEcFuwmObJOO8XNWbHCJxCWI1MVKSln06Nq9NQk`, copy only numbers after `/webhooks/` and before `/`. You should end up with webhook id (for example: `935906841974353921`), now paste it inside `webhook` property in config file.
## Disabling
To disable webhooks simply set `webhooks` property to `null`, like `webhooks=null`



