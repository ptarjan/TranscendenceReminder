# Changelog

## 1.0.12
- Update Interface to 120107 for patch 12.1.7

## 1.0.11
- Update Interface to 120105 for patch 12.1.5

## 1.0.10
- Fix: reading your Transcendence aura could error under WoW 12.x secret-value rules — the result is now safely coerced to a plain true/false
- Fix: replaced WoW API calls that were deprecated in 12.x

## 1.0.9
- Ready for WoW 12.1.0
- The Transcendence check can no longer fail during fights on 12.1, where buff information is sometimes hidden from addons — the reminder stays quiet until it can see your buffs again

## 1.0.8
- Fix a blocked-action error when the banner appeared or disappeared during combat. The banner still shows and hides correctly mid-combat; clicking it to place Transcendence re-enables as soon as combat ends.

## 1.0.7
- The reminder banner now appears even when the ready check happens while you're in combat (it previously stayed invisible until combat ended)
- Update for WoW 12.0.7
- Less background work while raiding — the addon now only watches your own buffs instead of everyone's

## 1.0.6
- Fix a UI error that could appear when the reminder tried to hide or show during combat. The banner now waits until combat ends to update, so pulling mid–ready check no longer throws an error.

## 1.0.5
- Update for WoW 12.0.5

## 1.0.4
- Fix vibrating banner — smooth glow animation only

## 1.0.3
- Fix CurseForge auto-publishing

## 1.0.2
- Click the banner to cast Transcendence

## 1.0.0
- Banner reminder during raid ready checks when Transcendence is not placed
- Pulse and glow animations
- Auto-hides when Transcendence is placed
