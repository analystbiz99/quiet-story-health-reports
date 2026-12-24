# Quiet Story Health Reports

By Dipal Patel. More about it: https://quietstory.online/lab-reports/

**Your lab reports, side by side.** Labs give you one report at a time. This free skill for Claude and ChatGPT reads your blood, urine and scan reports from any lab and lines up every test by date. It groups the tests by body area (liver, kidney, lipids, blood sugar, thyroid, blood count and more) and gives you one private page with charts to show your doctor.

It never gives a diagnosis. It shows your values against each lab's own range, says whether they went up or down, and asks you to talk to your doctor.

## Use it in Claude

Works on Claude's free plan. Set it up once, on a computer.

1. Download `healthcare-reports-claude-skill.zip` from [Releases](../../releases).
2. In Claude, open **Settings → Capabilities** and turn on **Create and edit files**.
3. Open https://claude.ai/plugins, click **Add**, then **Upload plugin**, and choose the zip. Don't see Plugins? Open **Customize → Skills**, click **+**, then **Create skill**, then **Upload a skill**, and choose the zip.
4. Add the connector (once):
   1. Open https://claude.ai/customize/connectors
   2. Click **+ Add**, then **Add custom connector**.
   3. URL: `https://reports.quietstory.online/mcp`, then **Continue**.
   4. Name: `QuietStory-Health-Report-Connector`
   5. For the sign-in method, choose **No sign-in**. Then click **Add**.
5. In a new chat, open **+ → Connectors**, switch on **QuietStory-Health-Report-Connector**, upload your reports and ask: *"Compare my reports and make a page for my doctor."*

On Claude's free plan you can add one custom connector.

## Use it in ChatGPT

1. Download `healthcare-reports-chatgpt-plugin.zip` from [Releases](../../releases). It holds the skill and the connector.
2. Open https://chatgpt.com/plugins and add the zip as a plugin.
3. Start a new chat with the plugin, upload your reports and ask: *"Compare my reports and make a page for my doctor."*

It works only on the website, with a ChatGPT plan and workspace that support custom connectors. The Free and Go plans don't support it, and a work workspace may need an admin to allow it.

## What happens to your data

- **No account** and no sign-in.
- Your reports are read in your own Claude or ChatGPT. The report server makes no AI calls.
- The page shows your **name, sex and age** with your results, and your report's file name in small print where it quotes the lab's own words. Nothing else from your reports.
- Each page is **encrypted** with a key that comes from its link, and the link isn't kept on the server.
- Claude **asks before making the link**. You can **add a PIN** before you share it.
- **Deleted after 40 days**, or at once with "Delete now". No backups.
- **Download a saved copy** and upload it next time with your new reports to compare.
- No tracking or ads, and hidden from search engines.

Full details: https://reports.quietstory.online/privacy

## Disclaimer

Quiet Story Health Reports is for viewing your own lab results only. It is not a medical device. It does not give a diagnosis or medical advice, and it is not certified under any healthcare standard or regulation. The values are read by AI and may contain mistakes: always check them against your original lab report, and talk to your doctor about your results. Don't use it in an emergency.

## What's in this repository

- `skills/quiet-story-health-reports/`: the skill (instructions, test list, wording rules, data format). The test list is made from the report server's own list, so it isn't edited by hand.
- `plugin.json` and `mcp.json`: the ChatGPT plugin and its connector.
- `.claude-plugin/plugin.json` and `.mcp.json`: the same for Claude.

The two zips on the [Releases](../../releases) page are made from these files. The report server that builds the pages is not part of this repository.

## Licence

MIT. See [LICENSE](LICENSE).
