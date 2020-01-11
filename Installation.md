**Requirements:**
- Python 3
- Slack
- Internet Connection
- Server or Herokuapp Knowledge for Always on Bot

**Installing:**

From Source

```
git clone https://github.com/M4cs/Slacky
cd Slacky/
pip3 install -r requirements.txt
python3 -m slacky
```

Using Docker (Much Easier Solution IMO)

```
# Run once to setup Config
python3 -m slacky
# Run again using Docker
docker-compose up --build
# After first
docker-compose up
```

**Configuration Setup:**

The bot reads from a config file. This config file will be generated through the wizard if you have not already made one. Below are links for grabbing the information needed for the config:

**Default Prefix (Use ~setprefix or set in config on startup to change):** `~`

**Get your legacy token for the bot:** https://api.slack.com/custom-integrations/legacy-tokens

**Get your User ID:** 

<p align="center">
  <center><img src="https://help.workast.com/hc/article_attachments/360042136214/Slack_member_ID.gif" />
</p>