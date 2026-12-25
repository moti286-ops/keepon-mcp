<div align="center">
<img src="logo.png" alt="Keepon" width="96">

# Keepon MCP

**Ask your AI assistant which clubs, cards and gift vouchers work at stores in Israel.**

[Add to Claude](https://keeponapp.com/mcp/claude) · [Setup guide](https://keeponapp.com/mcp) · [עברית](#עברית)
</div>

Keepon is a free Israeli app for coupons, gift cards and loyalty clubs. This is its public MCP server. It is read-only, free to use, and needs no account.

```
https://mcp.keeponapp.com/mcp
```

## What you can ask

| Question | Tool |
|---|---|
| I have Hitechzone and Max. Which one works at Castro? | `my_clubs_at_store` |
| Which clubs, cards and gift vouchers work at Castro? | `store_clubs` |
| Where is iPhone 17 cheapest in Israel? | `search_store` |
| Which influencer codes are there for FOX? | `influencer_codes` |

Store and product names work in Hebrew and English.

## Connect

**Claude (web and desktop)**

1. Open [this link](https://keeponapp.com/mcp/claude). The name and URL are already filled in.
2. Check that the address is `mcp.keeponapp.com`, choose **No sign-in** if asked, and add it.
3. Start a new chat and ask.

Free Claude accounts can add one custom connector.

**Claude Code**

```bash
claude mcp add --transport http keepon https://mcp.keeponapp.com/mcp
```

**Other MCP clients**

Use the URL above with the Streamable HTTP transport and no authentication. Many clients accept this format:

```json
{
  "mcpServers": {
    "keepon": { "type": "http", "url": "https://mcp.keeponapp.com/mcp" }
  }
}
```

## Good to know

- **Prices and codes change.** Check before you pay. Each code says whether it was tested at checkout and when it was last seen.
- **Influencer codes** come from public Instagram posts. Some of those posts are brand collaborations, and some shop links carry the influencer's affiliate tracking. Keepon is not paid to list or rank the codes.
- **Privacy.** The server cannot see your Keepon wallet. Store and product names are counted in anonymous search statistics. The clubs you name are not stored. [Privacy policy](https://keeponapp.com/privacy)
- **Limits.** Heavy use from one address is slowed down for a minute.

This repository holds documentation only. The server is hosted by Keepon and its source code is not published here.

## Links

- [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.keeponapp): `com.keeponapp/keepon`
- [Comparison of Israeli MCP servers](https://keeponapp.com/%D7%A9%D7%A8%D7%AA%D7%99-mcp-%D7%99%D7%A9%D7%A8%D7%90%D7%9C%D7%99%D7%99%D7%9D) (Hebrew, with an English summary)
- Found a mistake? Open an issue or write to hello@keeponapp.com

---

<div dir="rtl">

## עברית

**שואלים את עוזר ה-AI אילו מועדונים, כרטיסים ותווי קנייה עובדים בחנות, והתשובה מגיעה מ-Keepon.**

Keepon היא אפליקציה ישראלית חינמית לקופונים, לגיפט קארד ולמועדונים. החיבור הזה חינמי, לקריאה בלבד, ולא דורש הרשמה ל-Keepon.

### מה אפשר לשאול

- יש לי הייטקזון ומקס. מה מהם עובד בקסטרו?
- אילו מועדונים, כרטיסים ותווי קנייה עובדים בקסטרו?
- איפה הכי זול iPhone 17?
- יש קוד הנחה של משפיענית ל-FOX?

### איך מחברים ל-Claude

1. פותחים את [קישור החיבור](https://keeponapp.com/mcp/claude). השם והכתובת כבר מלאים.
2. בודקים שהכתובת היא `mcp.keeponapp.com`. אם שואלים על התחברות, בוחרים **No sign-in**, ומאשרים.
3. פותחים שיחה חדשה ושואלים.

בחשבון Claude חינמי אפשר להוסיף מחבר אחד כזה. [הוראות מלאות, כולל עוזרים אחרים](https://keeponapp.com/mcp)

### כדאי לדעת

- מחירים וקודים משתנים, אז בודקים לפני שמשלמים.
- קודי המשפיעניות פורסמו בפומבי באינסטגרם. חלק מהפוסטים הם שיתופי פעולה, ובחלק מהקישורים יש מעקב שותפים של המשפיענית. לא משלמים ל-Keepon כדי להציג או לדרג אותם.
- העוזר לא רואה את הקופונים ששמרתם באפליקציה. שמות של חנויות ומוצרים נספרים בסטטיסטיקה בלי פרטים מזהים, ורשימת המועדונים שלכם לא נשמרת.

</div>
