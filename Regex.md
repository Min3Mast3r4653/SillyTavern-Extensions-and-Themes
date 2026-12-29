# Regex
# Regex (Regular Expression)
[Back to main list](https://github.com/Min3Mast3r4653/SillyTavern-Extensions-and-Themes) | [Cheatsheet](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_expressions/Cheatsheet)<br>
Pattern enclosed between slashes for direct match as follows: `/abc/`<br>
To prevent `"` or `*` from being used altering the regex use `\*` or `\"`.
Using special characters for indirect matches as follows: `/ab*c/` - the `*` after `b` means `0 or more occurrences of the preceding item.` In the string `cbbabbbbcdebc`, this pattern will match the substring `abbbbc`.
## Examples
This cleans up the HTML that gets sent to help with cohesion and possibly token count.
```md
Script name: Clean HTML (From Outgoing Prompt)
Find regex: /\s?<(?!\!--)(?:"[^"]*"|'[^']*'|[^'">])*>/g
Replace with:
Affects
- User Input: No
- AI Output: Yes
- Slash Commands: No
- World Info: No
- Reasoning: No
Min Depth: Unlimited
Max Depth: Unlimited
Disabled: No
Run On Edit: Yes
Macros in Find Regex: Don't substitute
Alter Chat Display: Yes
Alter Outgoing Prompt: Yes
```
This colors **{{char}}:** without wasting tokens, this variant switches it to a slightly-dulled red in bold.
I recommend that you replace {{char}} with their actual name for scenario or multi-character cards.
```md
Script name: Colored Name
Find regex: /\**{{char}}:\**/g
Replace with: <b style="color: #FF3333;">{{char}}:</b>
Affects
- User Input: No
- AI Output: Yes
- Slash Commands: No
- World Info: No
- Reasoning: No
Min Depth: Unlimited
Max Depth: Unlimited
Disabled: No
Run On Edit: Yes
Macros in Find Regex: Substitute (raw)
Alter Chat Display: Yes
Alter Outgoing Prompt: Yes
```

This turns a one-line status marker into a styled HUD without spending tokens on HTML. Put the first line in your card's post-history instruction so the model emits only the marker; the regex paints it at display time. The model's history stays plain text because "Alter Outgoing Prompt" is **No**.
```md
Script name: Status HUD (container)
Find regex: /\[\s*状态\s*\|([\s\S]*?)\]/g
Replace with: <div style="display:flex;flex-wrap:wrap;gap:4px;padding:10px 14px;margin:10px 0;background:rgba(24,12,40,.72);border:1px solid rgba(255,47,160,.28);border-left:3px solid #ff2fa0;border-radius:8px;font-family:'Noto Sans SC',sans-serif">$1</div>
Affects
- User Input: No
- AI Output: Yes
- Slash Commands: No
- World Info: No
- Reasoning: No
Min Depth: Unlimited
Max Depth: Unlimited
Disabled: No
Run On Edit: Yes
Macros in Find Regex: Don't substitute
Alter Chat Display: Yes
Alter Outgoing Prompt: No
```
Then one script per field (runs before the container script), e.g. for a field named 好感:
```md
Script name: Status HUD (好感)
Find regex: /(?:^|\|)\s*好感\s*[:：]\s*([^|\]]+?)(?=\s*(?:\||\]))/g
Replace with: <span style="display:inline-flex;align-items:center;gap:6px;font-size:12px;color:#9d8fb8;padding:3px 10px;border:1px solid rgba(255,47,160,.28);border-radius:999px;background:#140a22;margin:2px 4px 2px 0">♡ 好感 <b style="color:#f1e9ff;font-family:monospace">$1</b></span>
Affects
- User Input: No
- AI Output: Yes
- Slash Commands: No
- World Info: No
- Reasoning: No
Min Depth: Unlimited
Max Depth: Unlimited
Disabled: No
Run On Edit: Yes
Macros in Find Regex: Don't substitute
Alter Chat Display: Yes
Alter Outgoing Prompt: No
```
The model emits `[状态|好感:20|地点:天台]`; the field scripts turn each `label:value` into a pill, and the container script wraps them. Generated for 10 genres (xianxia / cyberpunk / noir / …) by [Atelier](https://github.com/okgee/atelier-beautifier) — paste a character JSON, get theme + HUD scripts.
