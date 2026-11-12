# Discord

Messages from Discord already show in the notch without any setup (Settings, General, **Notifications from other apps**).

This page is about two extra things:

- **A status on your profile:** friends see your running focus timer, or the song that's playing.
- **Voice controls:** mute, deafen, and who is talking, in the notch's Sound tab.

Both need a free "application" on Discord's developer site. Piztki's Settings, Discord page walks you through it with the same five steps as below. The Discord desktop app must be running on the same PC.

## Step 1: Create your Discord application

Open [Discord's developer page](https://discord.com/developers/applications) and sign in if it asks. Press **New Application** at the top right, type the name `Piztki`, tick the box, and press **Create**. It is free.

## Step 2: Copy the Application ID

In your new application, stay on **General Information**. Find **APPLICATION ID**, press **Copy** under it, and paste it into the **Application ID** box in Piztki's settings. A few seconds later the step gets a check mark, and your status starts showing on your profile.

If the status is all you want, you can stop here.

## Step 3: Add the redirect (for voice controls)

This step and the next two are only for Mute, Deafen, and who is talking.

On the developer site, open **OAuth2** in the menu on the left, press **Add Redirect** under Redirects, paste `http://localhost`, and press **Save Changes** at the bottom.

## Step 4: Copy the Client Secret

Still on the OAuth2 page, find **CLIENT SECRET** and press **Reset Secret**, then **Yes**. Press **Copy** and paste it into the **Client Secret** box in Piztki's settings.

> **The Client Secret is like a password.** Paste it only into Piztki's settings and never send it to anyone. It is stored on your PC only.

## Step 5: Connect and press Authorize

Press **Connect** in Piztki's settings. The Discord app shows a small window asking if Piztki may control your voice settings. Press **Authorize**. The voice controls then appear in the notch's Sound tab while you are in a voice channel.

## Good to know

- **Voice controls work on your own Discord account**, the one that created the application. That is how Discord limits this kind of access.
- **The icon on your profile** is the application's icon. To change it, upload a picture under App Icon on the application's General Information page.
- **To disconnect,** switch off **Status on my profile** and **Voice controls** in Piztki's settings, or delete the application on the developer site.
