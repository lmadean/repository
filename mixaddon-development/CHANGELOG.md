# Changelog

## 0.225

- Mixlight now keeps its configuration in `/config/mixlight.json`. On first start it copies a valid `mixlight.yaml` and the parsed bridges into that file, leaves `mixlight.yaml` and `mosquitto.conf` in place, and the editor saves the JSON.

## 0.224

- Dimmer boards can use 4-channel RGBW lights in the configuration editor, and Home Assistant can control their colour, white channel, and brightness.

## 0.223

- Input boards show button and sensor rows without extra headings, virtual covers use raised and lowered blind icons and up and down button icons, and custom Area and Temperature each sit on their own full-width row.

## 0.222

- Virtual and custom boards use compact rows with static climate, cover, and Modbus type icons.

## 0.221

- Jump to board and Jump to bridge sit inside their own tabs, and dimmer and RGB channel rows share the same plain styling.

## 0.220

- Board editors use compact single-line rows with icon type menus, so relay, dimmer, and input boards take less space on a phone.

## 0.219

- The configuration page scrolls as one document on phones, short windows, and Home Assistant, so every board, mapping, and bridge control stays reachable, and the tab names stay fully readable on a narrow screen.

## 0.218

- The Bridge page can show and change clean session and try private for each connection, and those settings stay when an existing broker file is imported and saved.
- A trigger board `name` is kept on save and is no longer listed as an option the editor does not show.
- Startup no longer logs a Service not enabled error when no local Home Assistant MQTT service is enabled.

## 0.217

- The configuration page can add and edit 16- and 18-channel dimmer boards, mix single dimmers with RGB groups on those boards and on RGB 4/6/8 boards, and save them with the other output boards.
- Board types in the left board list start collapsed, and you can open or close each type to show its boards.
- When Reload finds a Mosquitto file Mixlight did not write, the Bridge page shows those bridges and any lines it cannot keep. You can review them, then confirm a one-time backup before Mixlight writes bridges from this page.
- Optional shield heartbeat timestamp sensor (`shield_heartbeat`, default off) replaces the 5-second alive log. MQTT discovery cannot keep that sensor out of the recorder; exclude `sensor.shield_heartbeat` if you turn the option on.
- Empty shield replies that are only zeros from the sequence field onward no longer log an unknown command sequence warning.

## 0.216

- MQTT bridges to other brokers can be saved from the configuration page, with their topics, and the local Mosquitto broker can be restarted from that page after a confirmation.

## 0.215

- No changes to the add-on itself since 0.214.

## 0.214

- Adding a board fills in the first free address for that kind: C then C2 for a custom board, V then V2 for a virtual board, and the next free number for an output or input board. Two boards of the same kind cannot share an address.
- The selected board in the sidebar is marked with a straight bar.
- Add board opens a menu so you pick the board type, and the board is created as that type.
- Output and input boards in the left navigation show the address and the name on one line, so more boards fit.
- Removing the last climate on a custom board asks whether to remove the board.
- Analog sensors show their reading in Home Assistant. A new reading is sent only when it moves by 8 counts.
- The Custom board no longer shows Add climate at the end.
- In the board editor, the board name is the first field and spans the full width for every board type.

## 0.213

- Wall button presses and real temperature and humidity changes can be written to the log. That log stays off until the Button and sensor log switch is turned on. Analog sensors are not logged.
- Covers, climates, and the shield switches now log the changes you can see, including when a sensor or climate becomes unavailable. An analog sensor uses the Button and sensor log switch, which stays off until it is turned on.
- The configuration editor can load and save custom boards that hold a Modbus air conditioner, and keeps every setting on them. Two custom boards cannot share an address, and a button cannot be mapped to one.
- Board Definition lists Modbus air conditioners under Custom, after Virtuals. A custom board can hold a Carisma floor, Carisma cassette, Daikin, or Schneider climate. The address of a board already in the file stays as it was loaded, two climates of the same kind on one board need different entries, and those boards stay out of Button Mappings.
- Analog sensor changes can be written to the log while Button and sensor log is on. Home Assistant still shows those sensors as unavailable.

## 0.212

- The configuration editor can load and save virtual boards that hold a climate or a cover, and keeps the settings it does not show.
- Board Definition lists climates and covers under Virtuals. A climate uses a temperature sensor plus heat and cool outputs, and a cover uses open and close outputs with optional open and close buttons. Virtuals stay out of Button Mappings, and on a phone a channel's type stays readable.
- Fixed an error when a Modbus air conditioner was stopped or restarted.
- Modbus air conditioners log mode, target temperature, fan, and swing from Home Assistant, and a room temperature only when it really changes. The thermostat low and high limits are named as limits.
- Board Definition lists each board under Outputs or Inputs and shows one board at a time. On a phone that list is a Jump to board menu, and the top bar stays on screen without covering the board as you scroll.
- Button Mappings filters also match what the headers show, including 'Button N', an output's address, and the board name or address underneath.

## 0.211

- On Button Mappings, the button or entity name is shown on the top line, with the board name or address underneath.
- Board Definition moves through output boards and input boards a page at a time, and brings a board into view when a save problem refers to one that is on another page.
- The thermostat logs when Home Assistant changes its mode or target temperature, and when it starts heating, starts cooling, or goes idle.
- Covers log when they open, close, or stop from Home Assistant or a wall button. An unnamed button reads as a button, and an RGB brightness change says the brightness.
- Lights, switches, dimmers and RGB lights log a plain line when Home Assistant, a wall button, or a timer changes them. Startup says how many saved states were restored.
- A later log line can say who caused an action: Home Assistant, a wall button, a timer, the thermostat, or startup restore.
- If one saved dimmer level or colour cannot be restored, the others still come back, and saving is not left off for the rest of the run. A problem preparing the settings file is shown as a Home Assistant persistent notification and as a warning in the add-on log.
- When mixlight.yaml has settings this page can't show, that warning is one line with a ! button. Saving stays on only when Mixlight can keep those settings as they are, and the button lists them.
- Keys from mixlight.yaml, including 1 and on, are sent to the configuration page as text.
- The add-on log is quiet by default and shows only human-readable NICE lines. Choose other categories in the add-on options or with the shield control switches.

## 0.210

- Startup no longer stops because this add-on sees itself as another Mixlight add-on. When a different add-on really is running, the log names that add-on and the slug this one detected for itself.

## 0.209

- A stopped or crashed Mixlight add-on no longer blocks startup. When another one really is running, the log names that add-on, whether it was seen from MQTT or the Supervisor, and its state.

## 0.208

- Only dimmer levels and light colours are saved. Reloading the configuration page does not drop a level that is being saved, startup does not replace those saved levels with defaults, and a broken settings file is left unchanged and shown in Home Assistant.
- The configuration editor follows the Home Assistant theme: dark when Home Assistant is dark, light when it is light, and it switches when Home Assistant switches.
- Input boards are no longer given a DMX line when the configuration is saved. They have no bus setting. A DMX line already written on an input board is left as it is.
- Saving the configuration keeps boards and settings the editor does not show, including covers, climates, and options such as timer and area.
- The configuration editor asks whether a new relay board is on Mixbus or DMX, shows that bus on output boards, and saves each board's dmx as chosen or loaded. Dimming and RGB boards are saved as DMX. An output board with no DMX setting is saved as DMX. RGB channel orders rgb, rbg, grb, gbr, brg, and bgr are shown and saved as written. A dimmer or an RGB light on Mixbus cannot be saved, and a restored backup is refused in that case.
- The add-on stays idle when another Mixlight add-on is already running, and the log names that add-on. It starts on its own once the other one stops. Restarting this add-on does not count as another one. Two add-ons that start in the same couple of seconds, or that both start while the broker is down, can both run. If the broker dies first and keeps the last online message, the other add-on stays idle until this one starts again.
- Entities you remove from the configuration disappear from Home Assistant after a restart. Entities that are still configured stay, with their state unchanged, and lights and covers do not move.
- If the add-on cannot use SPI, the log explains how to uncomment `#dtparam=spi=on` in `config.txt` on the boot partition and reboot. It then waits and exits so it can restart. A shield that is there but does not answer is unchanged.
- When saved entity states have not been stored yet, startup logs a warning and continues with the default states.

## 0.207

- If the shield does not start, or it never answers, the add-on logs the error, waits, and exits so it can restart, instead of staying up and reporting that it is fine. A short or incomplete reply is logged and that command fails, instead of crashing the service.
- Wall buttons and relays still work when the MQTT broker is stuck, the network drops, or the broker is not running at startup. The add-on connects when the broker comes up, and lights and covers do not move on their own.
- Boards marked `dmx: true` (unquoted) are now treated as DMX boards, as the docs always said, so check those boards.

## 0.206

- Restarting the MQTT broker no longer clears input readings or shows them unavailable. When the broker is back, each entity shows the state it kept during the outage, and lights and covers do not move.

## 0.205

- The first press of a button after the add-on starts switches the light. A button that is already held, or a switch that is already on, does not change the lights when the add-on starts.

## 0.204

- With two or more relay boards, each relay shows the right state in Home Assistant, and switching one relay leaves the others unchanged.
- With no relay boards configured, the add-on no longer sends the relay data command to the shield. Setups with one or more relay boards are unchanged.
- A temperature, humidity, or other input reading with no value now shows as unavailable in Home Assistant instead of 0. A real reading of 0 still shows as 0. 0% humidity shows as unavailable. The same happens when that board does not answer or the read fails. Input-board ADC entries have no sample, so they stay unavailable and can be removed.
- Lights, switches, dimmers, and other outputs keep their last state. They follow the add-on only: a crash, kill, or power loss shows them unavailable. A normal stop removes the entities.
- A thermostat stays available when it has no room temperature and shows that temperature as unknown. Heating and cooling are unchanged.
- If the broker reconnects, the last published state is sent to Home Assistant again and nothing in the add-on acts on that replay.

## 0.203

- No changes to the add-on itself since 0.202.

## 0.202

- The startup log no longer shows a Python syntax warning from the shield service.
- Board, output, button, and sensor names and addresses now show exactly as typed, including quotes and symbols.
- Loading the configuration shows an error when it fails, and Reload reports success only when the file was actually loaded.
- Closing or reloading the page warns you when there are unsaved changes.
- Save stays off until a configuration has loaded. An empty or unreadable configuration can't be saved over the file, and Restore stays available to recover a backup.
- A configuration that is incomplete or in the wrong shape is left unused, and the one already on screen stays.
- If the configuration file changed since it was loaded, Save asks you to reload it first.
- When the configuration has settings the editor can't show, it still appears, and Save stays off so those settings aren't lost.
- The configuration editor now refuses to save an empty or broken configuration instead of overwriting it.
- A configuration that cannot be read is no longer opened as an empty editor, and saving is refused when the file has settings the editor cannot keep.
- Add-on icons and logos now have transparent backgrounds, and the Mixlight 64-bit add-on shows its icon and logo.
- Saved entity states are kept in `/config/mixlight-settings.json`. On startup, `/data/store.json` is copied there when the new file is missing, and the old file is left in place.

## 0.201

- No changes to the add-on itself since 0.200.

## 0.200

- Renamed back to Mixlight Development and marked as experimental in the add-on store.
- Fixed the spelling of "Raspberry" in the add-on description.
- No changes to the add-on itself since 0.140. This is the build tested before Mixlight 64-bit 0.201.

## 0.140

- Development build for testing. Mixlight 64-bit first ships as 0.201; use that for normal use.
- No longer opens port 8099 on your network; open Mixlight from the sidebar.
