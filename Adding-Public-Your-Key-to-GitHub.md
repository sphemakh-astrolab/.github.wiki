To set up your SSH connection on Linux, you will generate a key pair in your terminal and then add the public half to your GitHub account.

## Step 1: Generate the Key Pair
Open your terminal and run the following command:

```
ssh-keygen -t ed25519 -C "your_email@example.com"
```

(Replace the email above with the one linked to your GitHub account.)

   1. Save Location: When it asks where to save the key, just press Enter to use the default location. However, note the save location just in case it's the expected default location. Do this by copying the default location in the prompt; you can use paste it later if you need to. 
   2. The Passphrase: It will ask for a passphrase. Type a strong one and press Enter. You will have to type it again to confirm.
   * Note: You won't see any characters moving while you type—this is normal security behaviour in Linux!
   
## Step 2: Copy Your Public Key
On Linux, you can use the cat command to display the content of your public key so you can highlight and copy it:

```
cat ~/.ssh/id_ed25519.pub
```

Highlight the entire output (it usually starts with ssh-ed25519 and ends with your email) and right-click to Copy.
## Step 3: Add to Your GitHub Account

   1. Log into your [GitHub account](https://github.com/)
   2. Click your profile photo (top-right) and select Settings.
   3. In the left sidebar, click SSH and GPG keys.
   4. Click the green New SSH key button.
   5. Give it a Title (like "Ubuntu Laptop") so you know which device it belongs to.
   6. Paste your key into the "Key" box and click Add SSH key.

## Step 4: Test Your Connection
To make sure everything is working, type this into your terminal:

```
ssh -T git@github.com
```

If you see a message saying "Hi [your-username]! You've successfully authenticated," you're all set!
