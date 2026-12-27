# Connect Claude to Ion

You talk to Ion, and Claude makes and changes the film. For that Ion uses **your own Claude plan**, through a free program from Anthropic called **Claude Code**. You install it once and sign in there once. Ion never sees your sign-in.

You need a paid Claude plan: Pro, Max, Ultra, Team or Enterprise. What you do in Ion counts toward the limits of your plan. Set aside about ten minutes.

## 1. Install Claude Code

1. Press the Windows key and X together. Click **Windows PowerShell** or **Terminal**.
2. Copy this line from [Anthropic's own guide](https://code.claude.com/docs/en/terminal-guide#windows) into that window and press Enter:

   ```
   irm https://claude.ai/install.ps1 | iex
   ```
3. Wait until you read "Claude Code successfully installed!". For a while nothing moves, that is normal. Then close the window.

Do this also if you already have the Claude app. Ion needs this version.

## 2. Sign in

1. Open the window once more. Type `claude` and press Enter. If it is not recognized, paste this line instead:

   ```
   & "$env:USERPROFILE\.local\bin\claude.exe"
   ```
2. Your browser opens. Sign in with the account that has your plan.
3. When you read "Login successful", press Enter. If it asks whether you trust a folder, choose no: Ion doesn't need that. Close the window.

## 3. Connect it in Ion

1. Start Ion. If it was open, close it and start it again.
2. Press Ctrl , and open **AI connections**. Click **Claude**.
3. "With your Claude plan" is chosen already. Click **Connect**.
4. Open a film and write a small wish in the chat, for example: `Make the title blue. Change nothing else.`

If something doesn't work, Ion says what is missing. Follow it, then press "Try again".

## What is sent

What you write in the chat, and the names, texts and settings of the open film, also of hidden and locked layers. It goes from Claude Code straight to Anthropic, never through a server of ours. Pictures of the film go there only after your yes.

Whether Anthropic may learn from what you send is a choice in your Claude account, not in Ion. Look there before you use the film of a client.
