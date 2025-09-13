Here’s a repo‑wide checklist of objects to document next.

Connections

* Discord
* ElevenLabs
* GoXLR
* Groq
* HEAT
* Ko‑fi
* Lumia
* MixItUp
* OBS WebSocket
* Patreon
* Playability
* SAMMI
* Spotify
* Stream Deck
* StreamElements
* Streamer.bot
* Streamlabs
* StreamSocket
* TikTok
* Tiltify
* Tipeee
* Twitch Bot
* Voicemod
* Websocket (custom)
* YouTube

Overlays

* Timer
* Raffle Wheel
* Chat Highlight
* Music Player
* Ending Credits
* Counter
* Ulule
* HEAT Debug
* Ad Break
* Distort
* Bits Wall
* Predictions
* Polls
* Chat Poll
* Bingo Grid
* Donation Goals
* Animated Text
* Custom Train
* Labels
* Unified

Trigger Types (by Category)

* CHAT_REWARDS: ANY_MESSAGE, CHAT_COMMAND, COMMUNITY_CHALLENGE_PROGRESS, COMMUNITY_CHALLENGE_COMPLETE, MESSAGE_ANSWER, REWARD_REDEEM
* TIMER: SCHEDULE, TIMER_START, TIMER_STOP, COUNTDOWN_START, COUNTDOWN_STOP
* TWITCHAT: CHAT_ALERT, EMERGENCY_MODE_START, EMERGENCY_MODE_STOP, HIGHLIGHT_CHAT_MESSAGE, HIGHLIGHT_CHAT_MESSAGE_CLOSE, SLASH_COMMAND, TWITCHAT_STARTED, WEBSOCKET_TOPIC
* USER: FIRST_TODAY, FIRST_ALL_TIME, FOLLOW, RAID, RETURNING_USER, USER_JOIN, USER_LEAVE, USER_WATCH_STREAK
* SUBITS: SUB, SUBGIFT, CHEER, TWITCH_COMBO, POWER_UP_MESSAGE, POWER_UP_GIANT_EMOTE, POWER_UP_CELEBRATION, HYPE_CHAT
* MOD: AD_STARTED, AD_APPROACHING, AD_COMPLETE, ANNOUNCEMENTS, STREAM_INFO_UPDATE, CLIP_CREATED, CLEAR_CHAT, PIN_MESSAGE, UNPIN_MESSAGE, SHOUTOUT_IN, SHOUTOUT_OUT, TIMEOUT, BAN, UNBAN, VIP, UNVIP, MOD, UNMOD, SUB_ONLY_ON, SUB_ONLY_OFF, EMOTE_ONLY_ON, EMOTE_ONLY_OFF, FOLLOW_ONLY_ON, FOLLOW_ONLY_OFF, SLOW_MODE_ON, SLOW_MODE_OFF, MONITOR_ON, RESTRICT_ON, MONITOR_RESTRICT_OFF, RAID_STARTED, QNA_START, QNA_STOP, QNA_DELETE, WARN_CHATTER, WARN_ACKNOWLEDGE
* HYPETRAIN: HYPE_TRAIN_COOLDOWN, HYPE_TRAIN_APPROACHING, HYPE_TRAIN_START, HYPE_TRAIN_PROGRESS, HYPE_TRAIN_END, HYPE_TRAIN_CANCELED
* CUSTOM_TRAIN: CUSTOM_TRAIN_START, CUSTOM_TRAIN_LEVEL_UP, CUSTOM_TRAIN_COMPLETE, CUSTOM_TRAIN_FAIL, CUSTOM_TRAIN_COOLDOWN
* GAMES: POLL_START, POLL_RESULT, PREDICTION_START, PREDICTION_RESULT, CHAT_POLL_START, CHAT_POLL_RESULT, RAFFLE_RESULT, RAFFLE_PICK_WINNER, BINGO_RESULT, BINGO_GRID_CELL, BINGO_GRID_LINE, BINGO_GRID_VIEWER_LINE, BINGO_GRID_ALL, BINGO_GRID_RESET
* MUSIC: TRACK_ADDED_TO_QUEUE, TRACK_ADD_TO_QUEUE_FAILED, MUSIC_START, MUSIC_STOP
* OBS: OBS_SCENE, OBS_SOURCE_ON, OBS_SOURCE_OFF, OBS_START_STREAM, OBS_STOP_STREAM, OBS_INPUT_MUTE, OBS_INPUT_UNMUTE, OBS_PLAYBACK_STARTED, OBS_PLAYBACK_ENDED, OBS_PLAYBACK_PAUSED, OBS_PLAYBACK_RESTARTED, OBS_PLAYBACK_NEXT, OBS_PLAYBACK_PREVIOUS, OBS_FILTER_ON, OBS_FILTER_OFF, OBS_RECORDING_START, OBS_RECORDING_STOP
* COUNTER_VALUE: COUNTER_ADD, COUNTER_DEL, COUNTER_EDIT, COUNTER_MAXED, COUNTER_MINED, COUNTER_LOOPED, VALUE_UPDATE
* GOXLR: GOXLR_FX_ENABLED, GOXLR_FX_DISABLED, GOXLR_BUTTON_PRESSED, GOXLR_BUTTON_RELEASED, GOXLR_SAMPLE_COMPLETE, GOXLR_INPUT_MUTE, GOXLR_INPUT_UNMUTE
* STREAMLABS: STREAMLABS_DONATION, STREAMLABS_MERCH, STREAMLABS_PATREON_PLEDGE, STREAMLABS_CHARITY_TIP
* KOFI: KOFI_DONATION, KOFI_MERCH, KOFI_SUBSCRIPTION, KOFI_COMMISSION
* STREAMELEMENTS: STREAMELEMENTS_DONATION
* TIPEEE: TIPEEE_DONATION, TIPEEE_SUB, TIPEEE_RESUB
* TWITCH_CHARITY: TWITCH_CHARITY_DONATION
* TILTIFY: TILTIFY_TIP
* PATREON: PATREON_NEW_MEMBER
* YOUTUBE: YOUTUBE_SUPER_CHAT, YOUTUBE_SUPER_STICKER, YOUTUBE_SUBSCRIPTION, YOUTUBE_SUBGIFT
* TIKTOK: TIKTOK_SUB, TIKTOK_GIFT, TIKTOK_LIKE, TIKTOK_SHARE
* MISC: STREAM_ONLINE, STREAM_OFFLINE, FOLLOWED_STREAM_ONLINE, FOLLOWED_STREAM_OFFLINE, HEAT_CLICK, PLAYABILITY_INPUT, CREDITS_COMPLETE, GOAL_STEP_COMPLETE, STREAMSOCKET_ACTION, VOICEMOD, VOICEMOD_SOUND_EFFECT

Trigger Conditions

* Operators: >, <, >=, <=, =, !=, contains, not_contains, starts_with, not_starts_with, ends_with, not_ends_with, empty, not_empty, longer_than, shorter_than
* Grouping: AND, OR (nested condition groups)

Trigger Actions

* animated_text
* bingo
* bingoGrid
* chat
* chat_poll
* chatSugg
* count
* custom_train
* customBadges
* customChat
* customUsername
* delay
* delete_message
* discord
* extension
* goxlr
* groq
* heat_click
* highlight
* http
* json_extract
* lumia
* mixitup
* music
* obs
* playability
* poll
* prediction
* raffle
* raffle_enter
* random
* reward
* sammi
* sfxr
* spoil_message
* streamerbot
* stream_infos
* timer
* trigger
* triggerToggle
* trigger_stop
* tts
* value
* vibrate
* voicemod
* ws

Related Concepts

* Placeholders: global, per‑event, counter {COUNTER_VALUE_*}, value {VALUE_*}.
* Permissions: per‑trigger permissions for chat events.
* Cooldowns: global and per‑user chat command cooldowns.
* Queues: named queues and per‑trigger priority.
* Conditional Steps: per‑action conditions and flow control (stop, delay).
* Scheduling: cron‑like schedules and repeats.
* Trigger Tree: folders, enable/disable inheritance.
* Slash Commands: params, context menu exposure, Discord sync.
* HTTP/WS I/O: outgoing HTTP requests, WebSocket payloads.
* OBS Persisted Data: get/set key/value storage in OBS sources.
* Counters: min/max, loop, per‑user vs global, leaderboard.
* Values: arbitrary string values, per‑user vs global.
* Timers & Countdowns: start/stop, overlay display, events.
* Labels: label placeholders and overlay configuration.
* Donation Goals: progress tracking + overlay.
* Games: raffle, bingo grid, chat polls, predictions.
* Custom Train: levels/progress/failure/cooldown mechanics.