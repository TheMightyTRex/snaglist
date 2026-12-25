[Help centre](../README.md) · Add and update
<!-- help: start / add -->

# Use the set-up tool

How-to

The set-up tool asks what you want Snaglist to do on your site. Then it gives you the files, the code and where each piece
goes. It also gives one prompt that has an AI assistant add it all in one go.

## Steps

1. Open the [set-up tool](https://themightytrex.github.io/snaglist/configure.html) (opens in a new tab).
2. Under **Your site**, enter its name and choose **What it is built with**, such as WordPress, React or plain
   HTML pages. The steps change to match.
3. Choose **What people can send**, **Where it goes**, **What reports record**, **Questions and ratings** and
   **When and how it shows**. The code updates as you go.

   ![The set-up tool. The choices for what people can send and where it goes are on one side. The other side has the prompt for an AI assistant with a Copy the prompt button, then Step 1, download Snaglist, with the command and a Download snaglist.js button.](../images/set-up-tool.png)

4. Select **Try these settings here** to try them on the set-up page itself.
5. Then either:
   - select **Copy the prompt** and paste it into your AI assistant with your project open, or
   - follow **Or do it yourself**. Download `snaglist.js` and save your settings as `snaglist-start.js` in the same
     folder. Add the two script lines where it says, and add the switch and labels if you chose them.
6. Open your site and select **Send feedback** to check it works.

## Things to note

- Your settings live in one small file, `snaglist-start.js`, next to `snaglist.js`. To change them later, edit
  that file, or make a new one with the set-up tool.
- Select 'Copy a link to these settings' to save your choices, or share them with someone else.
- The set-up tool runs in your browser. Nothing you enter in it is sent anywhere.

## Find out more

- [Add Snaglist to a website](add-snaglist-to-a-website.md)
- [Use an AI assistant to add Snaglist](use-an-ai-assistant-to-add-snaglist.md)
