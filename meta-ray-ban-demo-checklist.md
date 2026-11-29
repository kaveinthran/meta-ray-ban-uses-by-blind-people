# Meta Ray-Ban demo checklist — things to test

A checklist for demoing Meta Ray-Ban glasses to a blind user, built from the reported uses in the main research document (393 numbered entries as of 29 Nov 2026). Refreshed 29 Nov 2026 with late-November mailing-list reports and corrections to navigation, Aira, Muse, language support, audio accessibility and third-party development. Work through it in order, or pick the sections that matter. For each test, note what the glasses got right, what they got wrong, and what they refused to do. After the demo, note the three things that worked best and the three that failed — that is the most useful summary.

## A. Reading sign boards

- [ ] Read a street sign from a normal walking distance.
- [ ] Read a shop sign and a directional sign with arrows — check the arrow direction is right (one user found this 85–90% accurate).
- [ ] Read a bus service number aloud.
- [ ] Try a sign in dim light — dimly lit items are a known weak spot.
- [ ] Note: the glasses seldom read signs automatically; you usually have to ask, or use reading mode.
- [ ] Find dropped coins on the floor — a commenter, Facebook, 11 Aug 2026.

## B. Reading books, restaurant menus, papers and letters — word for word

- [ ] Read a page of a book word for word — use the prompt "Meta, perform OCR on this document and read it word for word".
- [ ] Read a restaurant menu, then ask specific questions: which salads are on it, what is in a dish, what are the prices.
- [ ] Read a letter and a bill — check it reads the numbers (amount owed, due date), not just a summary.
- [ ] Test a multi-column page (newspaper, statement or menu): ask Meta to preserve column order and check whether it jumps between columns or omits lines.
- [ ] Test a multi-page document from beginning to end; check whether it can continue without silently summarising or skipping pages.
- [ ] Read a short printed note, e.g. a flyer or a greeting card — including handwriting if available.
- [ ] Read a pregnancy test privately.
- [ ] Scan a QR code just by looking.
- [ ] Make a note of a phone number read off a printed note, door, mail or flyer.
- [ ] Watch out: Meta AI may summarise, omit, reorder or invent details instead of reading verbatim. Test the same page with the explicit OCR prompt and with Live AI; compare every line against the source. Small print and dense layouts remain weak spots. Do not use the result as the sole source for sensitive numbers or financial details.

- [ ] Stand still and close to the item until Meta replies, when reading labels in a supermarket — a commenter, Facebook, 18 Sep 2026.
- [ ] Reading prompts from the community guide: "read all visible text word for word", "do not summarize, read everything", "read the next line", "repeat the last sentence", "continue reading", "read each item and price line by line", "read the prescription label exactly" — Honorata Kaz guide, Facebook, 3 Jan 2026.
- [ ] Read email through the glasses — a commenter, Facebook, 15 Aug 2026.
## C. Walking with OOrion

- [ ] Walk a route with OOrion active and ask: "Let me know if there are obstacles ahead."
- [ ] "Alert me to approaching stairs."
- [ ] "Let me know where the door is."
- [ ] "Where are my keys?" and "What is in this tin?" — OOrion finds objects and guides you to them with spatial audio.
- [ ] "Which gate am I at?" in a station or airport-style setting.
- [ ] In a shop aisle, ask OOrion to describe the products on the shelves. Note: ScribeMe can be told to describe shelf items only; OOrion describes the surroundings including people, with no way found to limit it.
- [ ] If you need more prompts for this walk, I can give you some.
- [ ] Note: OOrion has been reported to work once and then stop connecting — if it fails, note it and try again.
- [ ] Try OOrion "find my cat" — it takes photos every few seconds and beeps to indicate where the pet is (left/right sometimes muddled).
- [ ] Note: OOrion descriptions update about every 2 seconds in Nearby Objects mode, and there is a ~15-minute time limit with Meta glasses — then close and restart.
- [ ] Note: OOrion has a daily generative-AI credit allowance and can cut off mid-use. ScribeMe was described as unlimited in a Sep–Oct 2026 user comparison, but verify current plan limits and subscription terms rather than assuming either service's allowance is unchanged.

- [ ] OOrion can be trained to find a personal object not in its database — a commenter, Facebook, 2 Apr 2026.
- [ ] OOrion works in Norwegian (with translation quirks); you can turn off the app's voice and use the phone's VoiceOver instead — a commenter, Facebook, 3 Apr 2026.
- [ ] OOrion developer workaround for the "on a call" bug: set OOrion to listen to the wake word/stop word only in foreground mode, not background — a commenter, Facebook, 13 Jul 2026.
## D. Reading expiry dates and bottle / packaging info

- [ ] Read a sell-by / use-by date — e.g. "What's the use by date of the yoghurt in my hand?"
- [ ] Read a bottle label and a tin — check it identifies the right product.
- [ ] Tell similar packages apart in the kitchen, and freezer bags of frozen food.
- [ ] Find a barcode while shopping.
- [ ] Try a label that is turned away from the camera — labels must face the camera, and small print is often missed.
- [ ] Read a medication bubble/blister pack — which week, which strip direction, which days.

## E. Reading a computer screen

- [ ] Read what's on a computer monitor — use OOrion, which users found more accurate for screens than ScribeMe.
- [ ] Read a checkout or payment machine screen.
- [ ] Note: reading a screen needs "reading mode" — the glasses seldom read screens automatically. ScribeMe tends to describe and then keep asking if you need anything, instead of just giving the description.
- [ ] Try reading a police scanner display (OOrion kept up with one in real time).

- [ ] Read a computer monitor when the PC goes quiet — the glasses report what is on screen (desktop, then black during an update); listen for drive/fan noise to tell a working machine from a dead one — Jeff Kenyon / VaShaun Jones, blind-t, 14 Oct 2026.
## F. Clothes — colours, styles, matching

- [ ] Hold up two items and ask which is which — e.g. black pants vs white/cream pants.
- [ ] Ask whether two items match, and whether their colours are cohesive.
- [ ] Ask for a recommendation: which of two pairs of shoes matches the outfit.
- [ ] Check picked-out clothes for stains or dirt before washing.
- [ ] Check whether a stain is gone after hand-washing a white T-shirt.
- [ ] Ask what colour an item is — including something delivered by post.
- [ ] Try a makeup question if relevant — e.g. checking a lipstick colour.

## G. Getting around and navigation

- [ ] Walk into an unfamiliar room and ask "What's in here?" — check the layout description.
- [ ] Find an empty seat in a room.
- [ ] Find an exit door.
- [ ] Ask for turn-by-turn pedestrian directions to a nearby destination — Meta v28 introduced this feature (2 Sep 2026), so the old "approximate distance only" note is outdated. Record whether each instruction is audible through the glasses, whether it announces cross streets and crossings, and whether it reroutes clearly. Availability may vary by country and city.
- [ ] Try indoor navigation in a mall or station.
- [ ] Check when the next train is arriving.
- [ ] Locate a specific cab by its number.
- [ ] Note: the glasses are not a mobility aid and cannot be relied on for obstacles — test with a cane as usual.

- [ ] "Hey Meta, directions to X" sends directions to the phone — a commenter, Facebook, 16 Jun 2026.
- [ ] Enable Location Always + Precise Location for the Meta AI app to get precise location answers — a commenter, Facebook, 13–20 Sep 2026.
- [ ] Ask for walking directions so the audio comes through the glasses, not hearing aids — Vicky Vaughan, SmartGlasses, 23 Oct 2026.
- [ ] Ask for clockface directions in room descriptions — "There is a chair at 2:00" — a commenter, Facebook, 1 Feb 2026.
- [ ] Navigation voice commands: "Hey Meta, navigate home", "directions to Walmart", "take me to Starbucks" — Martin Frazier, Facebook, 29 May 2026.
- [ ] Ask "is the sidewalk free of any obstacles?" — a commenter, Facebook, 11 Aug 2026.
- [ ] Navigation "continue straight" reminders in the Meta AI app (Vanguard) — Frequent (at most intersections), Occasional (long stretches only), Off (turns only) — Martin Frazier, Facebook, 29 May 2026. (Unverified — ChatGPT interpretation of a screenshot.)
- [ ] Find a security officer / police officer in public: "Hey Meta, help me find a security officer" — Honorata Kaz guide, Facebook, 3 Jan 2026.
- [ ] Find an accessible pedestrian signal button: "Hey Meta, where is the accessible pedestrian signal button" — Honorata Kaz guide, Facebook, 3 Jan 2026.
- [ ] Ask what cafes are in the area, with follow-ups on opening hours, food type and menu options — Vision Ireland (Joe Lonergan), SmartGlasses, 1 Oct 2026 (Groups.io archive).
- [ ] Try asking the glasses to find a specific address while walking — unconfirmed whether it works (Mich Verrier's open question, SmartGlasses, 29 Sep 2026, Groups.io archive).
- [ ] Test walking directions on a familiar route first, with a cane or guide dog and a sighted safety partner if appropriate. Check cross-street announcements, traffic awareness, driveway-versus-intersection distinctions, safe crossing prompts and rerouting. A blind user reported being directed onto an unsafe road; turn-by-turn availability does not make this a mobility aid (Kevin Minor, SmartGlasses, 25 Oct 2026).
## H. Be My Eyes and Aira through the glasses

- [ ] Call Be My Eyes ("Hey Meta, Be My Eyes") and ask a volunteer to identify something — e.g. the flavours of cans, or weights at the gym.
- [ ] Try an Aira call through the glasses — note whether video and audio both work (some Gen 2 users reported the video feed failing).
- [ ] Ask Aira to guide you through a space — e.g. around a shop, or from one point to another.
- [ ] If the Aira camera feed fails, record all relevant versions before troubleshooting. Aira's 22 Oct 2026 guidance listed Meta AI 129.01/.1 or later, Aira Explorer 4.18.4 and Meta's Aira integration software 8.0.0; update each glasses pair, restart the phone for 30 seconds, close excess apps, open Meta AI before powering the glasses on, wait for connection, then open Aira. These are historical version numbers, not a claim that they are still current. [Aira's versioned guidance](https://aira.groups.io/g/main/message/24186).
- [ ] Note: there is no voice command to start an Aira call — check how the call is started.
- [ ] Try long-pressing the touchpad to call a Be My Eyes volunteer (new feature — check it is enabled in the Meta AI app accessibility settings).
- [ ] Try "Hey Meta, Be My Eyes with [name or company]" to reach a trusted contact or trained support rep.
- [ ] During a Be My Eyes call, double-tap the capture button to move the camera, microphone and speakers between the glasses and the phone.
- [ ] Note: the Be My Eyes camera sits on the left of the frame, field of view about 70° horizontal and 86° vertical; volunteers cannot zoom or switch cameras — turn your head slowly.

- [ ] Aira free minutes: unpaid members get a free five-minute call every ~36–48 hours; paid members a free 35-minute call every 24 hours; £20/month for a 30-minute package — a commenter, Facebook, Aug 2026.
- [ ] Do **not** assume the Meta action button can launch Aira: Aira's Community Support Specialist said "not at this time" (25 Nov 2026). Separately test the Aira "Hey Siri" Shortcut, which can open Aira Explorer and initiate a call; this is a Siri/phone shortcut, not direct action-button integration. [Aira's answer](https://aira.groups.io/g/main/message/24270); [Siri Shortcut demo](https://www.youtube.com/watch?v=aNNXbAJiMxw).
- [ ] Test the Gen 3 action button's one-assignment-at-a-time behaviour. Try changing the assigned task/custom prompt; community reports say a custom prompt should be under 50 characters and may not persist, so keep a copy. Do not confuse a Meta AI custom prompt with launching a third-party app.
- [ ] Aira can connect to a PC and remotely control it (not through the glasses) — a commenter, Facebook, 20 Nov 2025.
- [ ] Update connected apps individually: Meta AI app > connected apps (Aira, ScribeMe, OOrion) — each has its own update button; both pairs can be updated at once — Martin Frazier, Facebook, 23 Oct 2026.
- [ ] Test ScribeMe's current public Live Assist integration with the glasses: ask it to read signs, locate a doorway or seat, and describe changing surroundings. ScribeMe's official Meta-glasses integration was released in July 2026; do not assume the old phone-camera-only limitation still applies. Check the current app version and platform-specific pairing steps.
- [ ] If upgrading from an old ScribeMe beta installation, use the beta-to-public migration workaround only if needed: disconnect the glasses in ScribeMe settings, close the app, turn off developer mode in Meta AI, reopen Meta AI, then follow the current ScribeMe pairing steps. This is a historical migration workaround, not a requirement for every new public installation — Martin Frazier, Facebook, 19 Jul 2026.
- [ ] OOrion stop: say "Hey Meta, hang up this call" to return control to Meta AI — Michael Coughlin, Facebook, 20 Oct 2026.
## I. Live AI and live translation

- [ ] Turn on Live AI and walk through a place — see whether the description keeps up as things change (it is slow to update and can lock onto one thing).
- [ ] Ask Live AI to alert you when you reach something — it will not proactively alert; it only answers when prompted again.
- [ ] Try live translation between English and Spanish. Separately test Meta AI voice commands in Malaysian (Bahasa Melayu) if using a supported Malaysian-market device with v30; this is not proof that Malay is available as a Live Translation language.
- [ ] Try conversation focus in a noisy room — the glasses amplify the voice of the person you are looking at.
- [ ] Ask Live AI to describe the view from a car passenger seat.
- [ ] Note: Live AI stops working at 60% charge (reported).
- [ ] Note: the return translation appears on screen — the other person cannot hear it from the glasses' speaker.

- [ ] Use Live AI for reading rather than "Hey Meta" prompts — better results — a commenter, Facebook, 13 Jan 2026.
- [ ] Historical June–July 2026 report: Conversation Focus had a 3-hour monthly free allowance and 15 hours/month for Premium. Verify the current allowance and subscription name in Meta's live plan information before relying on these figures.
- [ ] Microphone-enhancement setting for loud environments; "conversation boost" feature — a commenter, Facebook, 6 Jan 2026.
- [ ] Detailed Responses toggle: Meta AI app > glasses settings > "Detailed Responses" — a commenter, Facebook, 10 Mar 2026.
- [ ] Gen 3 on-device OCR "isn't quite released yet" — a commenter, Facebook, 3 Oct 2026. (Unverified.)
- [ ] Action-button prompt for UK users without Live AI: "look and tell me what the screen or sign says" — Max Finney, Facebook, 2 Sep 2026.
## J. Hands-free calls, messages, music and photos

- [ ] Make a hands-free call and send a message without touching the phone.
- [ ] Listen to music or an audiobook while walking — check the open-ear sound and whether you can still hear the environment.
- [ ] Test the right-arm touch gestures: single tap to resume/pause media, slide forward/back to raise/lower volume, double-tap to answer/end a call. Check whether a stray touch starts the last-played media.
- [ ] Read a text message privately through the glasses.
- [ ] Take a photo by voice ("Hey Meta, take a photo") and send it to a WhatsApp contact.
- [ ] Start a WhatsApp audio call, then double-tap the capture button to share the camera view with the person helping you.
- [ ] Take a video by voice: "Hey, Meta, make a video recording."
- [ ] Try sending an iMessage through the glasses (enable the phone message app in the Meta AI app and sync contacts first).
- [ ] Try "Hey Meta, call that number" while reading a document.
- [ ] Try putting AirPods in while wearing the glasses — audio comes through the AirPods.
- [ ] Check the voice commands: "Hey Meta, battery status", "pair Bluetooth", "connect to Wi-Fi", "set a reminder".
- [ ] If Muse is enabled for the glasses, test a hands-free capture-to-action workflow: save an overheard product name, compare prices including shipping, draft a message, check calendar availability, or extract a flyer date/address for a calendar entry. Verify each connector permission separately; review drafts and confirm before anything is sent or published. Record which steps require the Muse app and VoiceOver.
- [ ] Try Audible voice control: skip chapters back and forth by voice.
- [ ] Try identifying a song playing overhead in a shop.
- [ ] Try SoundScape through the glasses — start it on the phone before putting the glasses on. Hear what you pass on the left from the left side and right from the right; audio beacons to a destination — Mich Verrier, SmartGlasses, 25 Oct 2026. (SoundScape/Voice Vista do not connect to the glasses — they run on the phone and use whatever headphones are connected; the glasses are merely the Bluetooth headphones — Frank Ventura.)

- [ ] Automatic Message Readout: Meta AI app > Device Settings > [glasses] > Communication > Phone > Automatic Message Readout (off by default; glasses must be on to enable it; contacts must be linked) — a commenter, Facebook, 15 Sep 2026.
- [ ] Enable cellular data for the Meta AI app (Settings > Cellular > Meta AI on) so the glasses work out of Wi-Fi range — a commenter, Facebook, 13 Jan 2026.
- [ ] Turn Wi-Fi off and use mobile data — more effective when the glasses struggle — a commenter, Facebook, 5 Jun 2026.
- [ ] Cupping a hand near the ear makes the glasses louder for hearing-aid users — a commenter, Facebook, 14 Sep 2026.
- [ ] Set up a custom gesture to call the AI without speaking — a commenter, Facebook, 17 Jun 2026.
- [ ] Voice control suits people who struggle with technology or cannot navigate phone interfaces — a commenter, Facebook, 22 Sep 2026.
- [ ] Ask Meta what's in front of you before taking a photo, to know what the camera will capture — Kyle Lafee, Facebook, 24 Oct 2026.
- [ ] Take a photo with the capture button — single tap on the button on top of the right arm (click sound); the camera is very wide-angle (about 120°), so you do not need to aim exactly; find the photo in the Meta AI app under Menu > Media, and it should also auto-export to the phone's camera roll — Sarah k Alawami and Tessa, SmartGlasses, 22–23 Sep 2026 (Groups.io archive). (Processing-time reports conflict: Tessa said usually a minute or two; another commenter said 2–5 seconds.)
- [ ] Teach Meta names: "Hey Meta, remember this person as [mother/father/friend]"; "Hey Meta, remember this address as my home address" — Joe Page, Facebook, 2 Mar 2026.
## K. Food, cooking and shopping

- [ ] Identify dishes and signs at a buffet.
- [ ] Check food doneness — e.g. are the mozzarella sticks golden brown?
- [ ] Ask for a recipe and have cooking directions read aloud; ask what temperature the oven is on.
- [ ] Identify grocery delivery boxes and sort them into freezer and fridge.
- [ ] Find a product on a shop shelf with ScribeMe or OOrion while walking the aisle.
- [ ] Ask "what section of the store am I in?" while shopping.
- [ ] Ask where the food is on a plate (e.g. at a large gathering).
- [ ] Try a hands-free timer while cooking with gloves on.
- [ ] Ask the prices of items while shopping — a commenter, Facebook, 11 Aug 2026.

## L. Battery, fit and practical checks

- [ ] Check battery: Live AI drains it fast (20–30 minutes reported); Aira about 70 minutes. Note how long the demo lasts on one charge.
- [ ] Try the fit: weight, slipping, comfort over time. Check the Gen 3 action button — it supports a configurable action/custom prompt, but only one assignment at a time; test changing it and whether the prompt persists. Do not expect it to launch Aira directly.
- [ ] Check what happens with no signal — in some shops and supermarkets the glasses do nothing at all.
- [ ] Check charging: the case and glasses signal with a blue light and no audio tone — confirm how a blind user knows they are charged.
- [ ] Note the microphone in noise — traffic, wind, a hawker centre.
- [ ] Check the wiggle fix: if the glasses won't charge in the case, wiggle them side to side.
- [ ] Check the privacy settings: turn off "Hey Meta" if you want, keep photos off Meta's cloud, stop sharing additional usage data, and disable "Store visual data from AI experiences".
- [ ] Check the firmware version (Device settings > General > About); updates come through the app, not the App Store.
- [ ] Test v29 audio accessibility: Device settings > Audio > Accessibility > Mono audio and Audio balance. Mono should send the same sound to both sides; balance should shift Meta AI responses/notifications toward the selected ear.
- [ ] Note: the glasses pair to one phone at a time — to use them with another phone you must unpair and re-pair (or turn Bluetooth off on the devices not being used).
- [ ] Note: in heavy rain the FAQ says remove the glasses; a hooded jacket, cap or umbrella are the reported workarounds.
- [ ] Note: the warranty form is partly inaccessible; if buying from Best Buy, note the replacement/protection option and that the warranty does not transfer to a replacement pair.
- [ ] Note: prescription lenses will not fit some scripts — check before buying.

- [ ] "Never turn your glasses off. Leave them on when you charge" — conflicts with item 229 (power off after each use); report as conflicting advice — a commenter, Facebook, 1 Feb 2026.  Second report, 22 Sep 2026 (Claire Randall thread).  many further instances in a single thread — Monte Single (over a year, never turns them off before putting them in the case), Kenny Nead (almost two years, never turned them off), Sieghard Weitzel (never turns them off; they charge just fine), Mary Rickert, Bob Acosta and Michael Hingson, 31 Dec 2025–2 Jan 2026; Mary Rickert notes power on/off does not seem to matter for charging but would like the company to say what to do. (Groups.io archive) (Still conflicts with item 229.) second and third instances — Becky Frankeberger, SmartGlasses, Jan 2026 ("Do not turn the Meta glasses off when you put them in the case… I have never turned my Meta glasses off" in a year); John Harden, 19 Jan 2026 ("I never turned the glasses off"). (Groups.io archive) (Still conflicts with item 229.)  Earlier instances — Butch, SmartGlasses, 14 Jun 2025 ("I have never turned mine off with that switch. I leave them on all of the time"); Troy Burnham, 14 Jun 2025 (leaves them powered on; turning off and back on once solved a problem — maybe worth turning off once in a while so they can reset). (Groups.io archive)
- [ ] Wearable battery chargers from Amazon, ~$30 each, effective — a commenter, Facebook, 19 Apr 2026.
- [ ] Carry a second pair and swap when the battery runs low — a commenter, Facebook, 19 Apr 2026.
- [ ] Ear cushions (sock over the arms, from Amazon), moleskin, short breaks in the first weeks, for ear comfort — a commenter, Facebook, 8 Jun 2026.
- [ ] Turn off Bluetooth on other devices (e.g. braille display) in crowded-signal areas; double-press capture to stabilise a connection; toggle phone Bluetooth off/on to reset a flaky connection — a commenter, Facebook, 10 Dec 2025.
- [ ] Very gently pull the bows of the glasses slightly apart to relieve ear pressure (the app itself advises this) — a commenter, Facebook, 18 Mar 2026.
- [ ] Try before you buy at Best Buy (staff expert), LensCrafters (half-hour one-to-one), an NFB chapter meeting, or Costco (easy returns) — a commenter, Facebook, 5–13 Sep 2026.
- [ ] A local optical shop can put a prescription into Meta glasses — a commenter, Facebook, 2 Sep 2026.
- [ ] Check where the camera is on your model — Ray-Ban: upper left from the wearer's perspective (hold items slightly to the left); Oakley Vanguard: centre — Butch / Sieghard Weitzel / Steve Nutt, SmartGlasses, 23–27 Oct 2026.
- [ ] Check the firmware version: Meta AI app > Device settings > General > About; firmware updates are not automatic even with auto-updates on — Shaun Oliver / Troy Burnham, SmartGlasses, Oct 2026.
- [ ] On iPhone with iOS 27.2, check whether firmware 130 routes VoiceOver to the glasses when they power on even if Bluetooth audio is set to Speaker; test switching VoiceOver output back to iPhone with the rotor (single-user report, Sarah k Alawami, 24 Nov 2026).
- [ ] On Gen 3, test both speakers independently, after several hours of use, and after a restart; one user reported speaker failure after five hours and returned the pair after resets failed.
- [ ] Nose pads can cover the wear sensors and stop the glasses working — check pads do not cover the half-moon sensor areas — Kay Malmquist, SmartGlasses, 29 Aug 2026.
- [ ] Look for the community member's smart-glasses guide in the Facebook group files (Description and Orientation; Finding Help in Public and Crowded Places; Using the Smart Glasses as a Reading Assistant) — a commenter, Facebook, 17 Nov 2026.  The guide was uploaded to the group file folder on 3 Jan 2026 (Honorata Kaz) — earlier than the 17 Nov 2026 mention; prompts from it are in the checklist above.
- [ ] Meta veteran AI glasses accessibility training — a commenter, Facebook, 25 Jul 2026.
- [ ] Shake the phone to send Meta feedback about a problem — Sarah k Alawami, SmartGlasses, 25–26 Oct 2026.
- [ ] Ask the glasses whether they are up to date — "Hey Meta, what's the new update? Are my glasses up-to-date?" — Ernie Mulligan, SmartGlasses, 6 Oct 2026.
- [ ] Note: the glasses keep charging in the case after the case is unplugged (reported at 100%) — Kyle Lafee, Facebook, 26 Aug 2026.
- [ ] UK disconnect fix: phone Settings > Meta app > Background App Refresh off, then on again — Eamonn MacNeill, Facebook, 3 Oct 2026.
- [ ] Siri can open and close the Meta app — a commenter, Facebook, 30 Jul 2026.
- [ ] Power off via the switch on the left arm, then wait a couple of minutes for reconnection — a commenter, Facebook, 22 Sep 2026.
## M. What not to expect — known limits to confirm

- [ ] Do not assume exact OCR: Meta AI may summarise, omit or invent details rather than read a page word for word; check columns, dates, numbers and every line against the original. Avoid using it as the only reader for sensitive or financial information.
- [ ] It may repeat an earlier view when you present a new object or document. Try an explicit "look and read" or "what am I holding" prompt, but treat this as a user-reported workaround, not a guaranteed refresh command.
- [ ] It can misidentify ordinary objects (one totally blind user reported an empty garbage-bag holder described as a tissue holder) and may stop responding in shops with a prompt to keep the Meta AI app open on the phone.
- [ ] Gen 3 hardware is not immune to failure: one user reported speaker failure after about five hours, unresponsive to soft/factory resets. This is an individual report, not a failure-rate estimate.
- [ ] Number plates and some medical labels: the AI refuses to read them.
- [ ] Gender: it will say "two people in front of me" but not their gender.
- [ ] Left and right can come out reversed for obstacles.
- [ ] It will not describe people in detail when asked (Meta AI refuses).
- [ ] Long passages: it struggles; for multi-page documents phone OCR is faster.
- [ ] It cannot keep a to-do list — it randomly drops items and refuses to delete completed tasks.
- [ ] Follow-up questions can be ignored — Meta keeps talking instead of listening.
- [ ] You can only message or call people in your contacts — you cannot give Meta a phone number by voice.
- [ ] UK English voices can disappear after an update (and a factory reset will not bring them back).
- [ ] Live AI may not be available at all in your country (Estonia, South Africa, UK, Australia reported).
- [ ] The Meta app may not work with TalkBack on Android.
- [ ] It cannot hear you well in noisy environments.
- [ ] Video files are very large and hard to store or upload.
- [ ] It gets hot and stops in extreme heat (100°F) and cold (−30°F).
- [ ] It may not be loud enough if you wear hearing aids, and Bluetooth can stream to either hearing aids or glasses, not both.
- [ ] Left/right errors can be trained down by staging items and correcting the glasses — a commenter, Facebook, 20 Aug 2026.
- [ ] Toggle Meta AI off/on to jump-start the AI for a few hours — a commenter, Facebook, 10 Dec 2025.

## N. Further test points — Groups.io archive, pages 10–35 (Jun 2025–Jul 2026)

- [ ] **To factory reset the glasses without watching any lights: with the glasses powered on, press the capture button 5 times, then hold the capture button down for 5 seconds — the glasses reboot and are in pairing mode; set up from scratch** — Earle Zwicker, SmartGlasses, 10 Jul 2025. (Groups.io archive) (These are the instructions in the Meta AI app, per Earle Zwicker.)
- [ ] **Another blind-friendly factory-reset method: first turn the glasses off with the slider switch on the inside of the left arm; once off, push the capture button on the right arm and hold it, then with the other hand slide the power switch on (towards the lens); hold for a count of 6 or 8, then let go; wait 1 minute; fold the arms and put the glasses in the case (they must be paired again first to set up); also remove the glasses from the iPhone's Bluetooth devices — Settings > Bluetooth, find the glasses, "More Info", "Forget" — then hold the case button (completely flush, near the charging port) for a count of 5 to put the glasses into pairing mode** — Sieghard Weitzel, SmartGlasses, 10 Jul 2025. (Groups.io archive)
- [ ] **If the accessibility / detailed-responses option doesn't appear after a glasses update, force-update the Meta AI app via the App Store** — Robin east, SmartGlasses, 11 Jul 2025. (Groups.io archive) (After the glasses updated to 16.1, "enable more description" under accessibility was not showing until the app was force-updated.)
- [ ] **If the glasses keep telling you to open the Meta AI app on your phone, redo the setup — there is a step asking if you want to turn on Meta AI; turning it on solves it; once paired and setup is complete, you do not have to open the Meta AI app to use the glasses, only be in Bluetooth range of the iPhone** — Troy Burnham, SmartGlasses, 9 Jul 2025; a commenter, 9 Jul 2025. (Groups.io archive)
- [ ] **To sign up for early access: on your phone or computer, go to https://www.meta.com/smart-glasses/early-access-program/ and follow the prompts — you'll need the glasses' serial number, in the Meta AI app under general/about; early access is registered to you and your Meta account, not to a specific pair of glasses with a specific serial number** — Jennie Facer, SmartGlasses, 30 Jun 2025; Sieghard Weitzel, 4 Jul 2025. (Groups.io archive)
- [ ] **In the phone's Settings > Applications > Meta AI: set Location to Always; set Contacts to Full access if you want to make phone calls from the glasses hands-free; set Photos to Full access if you want photos taken with the glasses' button saved to the camera roll** — John Harden, SmartGlasses, 5 Jul 2025. (Groups.io archive) (Suggested as a fix for the glasses asking to re-enable Meta AI on every boot — it did not fix the problem for Maria Friozzi, 6 Jul 2025.) Earlier instance — Maria Friozzi / Kayla Bentas, SmartGlasses, 30 Apr–4 May 2025: iPhone Settings > Apps > Meta AI > Location (Always / When Using the App). (Groups.io archive)
- [ ] **When moving to a new phone: delete the Meta AI app completely from the old phone (or factory-reset the old phone) so the glasses aren't still paired to it — this problem has occurred for others for the same reason** — Jody Ianuzzi, SmartGlasses, 4 Jul 2025; Tom, 5 Jul 2025. (Groups.io archive)
- [ ] **Factory-reset variant for a new phone: slide the on/off switch on the left arm to the off position (away from the lenses), then hold the camera button and, while holding it, slide the switch back to the on position, continuing to hold it a bit; then put the glasses in the case, push and hold the case button for 5 or 6 seconds to put them in pairing mode, then connect on the new iPhone in Settings > Bluetooth — if the glasses are already there, swipe down to "More Info" and tap "Forget" first** — Sieghard Weitzel, SmartGlasses, 5 Jul 2025. (Groups.io archive)
- [ ] **If a call's sound is on the phone instead of the glasses, turn the glasses off and back on again** — John Harden, SmartGlasses, 3 Jul 2025. (Groups.io archive)
- [ ] **Check for a Meta AI app update on the phone as well as a glasses update in the app** — janet gross, SmartGlasses, 28 Jun 2025. (Groups.io archive)
- [ ] **To answer a second call and hang up the first: do a 2-finger double tap on the phone** — Monte Single, SmartGlasses, 29 Jun 2025. (Groups.io archive) (There is also a way to answer the second call without hanging up on the first, per Monte Single — not explained in the thread.)
- [ ] **If music won't play through the glasses: try starting the music on the phone before putting the glasses on; or disconnect and reconnect the music service in the app — disconnecting and reconnecting Apple Music fixed all services at once; keep the music app on the phone and logged in permanently** — Kenny Nead, SmartGlasses, 28 Jun 2025; Charles Adkins, 28 Jun 2025; Larry Lumpkin, 28 Jun 2025. (Groups.io archive)
- [ ] **If the glasses are stuck in Live AI after an update (won't take pictures or respond to "hey meta"): say "stop live AI"; rebooting the phone also fixed it** — Larry Wayland, SmartGlasses, 27 Jun 2025; Debbe Gabe, 27 Jun 2025; tina sohl, 27 Jun 2025. (Groups.io archive) (To use Live AI, say "start live AI"; to stop a Live AI session, say "stop live AI" — Live AI uses the battery much faster.)  Vicky V, SmartGlasses, 7 Jun 2025: "You can get Metta answers without having to say 'Hey Metta' by first saying, 'Hey Metta start Live AI'. From then on, you only need to ask your question to receive an answer." (Groups.io archive)
- [ ] **If the glasses say you don't have the ability set up for text messages, check that the phone is connected in the Meta AI app's communication settings** — Jennie Facer, SmartGlasses, 26 Jun 2025. (Groups.io archive) (Lovette Yewchan confirmed the phone was connected and the problem persisted.)
- [ ] **Case LED meanings: with the case empty — fully charged is a green solid light, not fully charged is an orange solid light, low battery is an orange blinking light; with the glasses in the case — pairing is a blue blinking light turning to blue solid, fully charged is green solid, charging is orange solid, charging error is red blinking, auto-shutdown is red blinking, incoming call is white blinking, turning on is white pulsing to green solid, taking a picture is 1 white blink, during a video call and streaming it is white solid** — a commenter, SmartGlasses, Jul 2025 ("Manual" thread). (Groups.io archive) (The closing clasp on the front flap is the LED light.)
- [ ] **When you connect the glasses there are two separate sets of tones — the first indicates when the glasses wake up, and the second indicates when they are connected to your phone** — Donna Goodin, SmartGlasses, 25 Jul 2025. (Groups.io archive)
- [ ] **To get the glasses to respond to commands, set up voice activation in the Meta AI app settings while wearing the glasses and with them successfully connected** — Donna Goodin, SmartGlasses, 25 Jul 2025. (Groups.io archive) (The settings also let you enable or disable Live AI and choose the voice.)
- [ ] **To receive glasses updates, pair the glasses with Wi-Fi: turn on the glasses, put them in the case, then navigate to settings in the Meta AI app and enable Wi-Fi** — Dan, SmartGlasses, 25 Jul 2025. (Groups.io archive) (The glasses may update the first time you use them.)
- [ ] **If you get "please reconnect your phone to the internet": take the glasses off, fold and unfold them and try again; if that doesn't work, turn them off with the switch on the glasses and try again** — Lovette, SmartGlasses, 24 Jul 2025. (Groups.io archive)
- [ ] **If the glasses won't read a whole menu, take a picture of the menu and read it in the Photo app** — a commenter, SmartGlasses, 30 Jul 2025. (Groups.io archive)
- [ ] **You can say "Hey Siri" instead of "Hey Meta" — the glasses are also a Bluetooth speaker/headset, so with Hey Siri turned on you can bring up Siri and speak a phone number for Siri to call** — a commenter, SmartGlasses, Jul 2025 ("Manual" thread). (Groups.io archive)
- [ ] **Prompt Meta AI the way you would ask a person — ask for the specific information you want ("what are the cooking instructions") rather than "what's written on this packet"** — Léonie Watson, TAVIP blog, Jun 2025 (forwarded to SmartGlasses, 16 Jul 2025). (Groups.io archive) (Asking "what's written on this packet" got only "The packet appears to be an item of food, possibly fish or seafood" for a box of fish fingers; asking for the cooking instructions got "180C for 20 minutes".)
- [ ] **To delete your prompts to Meta, use the History tab in the Meta AI app; to delete photos you took from the glasses, use Gallery** — Dominique Farrell, SmartGlasses, 17 Jul 2025. (Groups.io archive)
- [ ] **To enable Be My Eyes: in the Meta AI app go to the Devices tab, then the button for your glasses' settings (labelled with the unique name of your glasses, e.g. "Skyler 111 N, settings"); under the Accessibility heading you'll find the Be My Eyes button — the more-detailed-descriptions option is in the same place** — Léonie Watson, TAVIP blog, Jun 2025 (forwarded to SmartGlasses, 16 Jul 2025). (Groups.io archive)
- [ ] **To pause the glasses when you remove them from your face: go to the Meta settings, auto, and select auto pause** — a commenter, SmartGlasses, Jul 2025 ("Manual" thread). (Groups.io archive)
- [ ] **Selecting "adapt volume automatically" adjusts the volume of the glasses based on your environment** — a commenter, SmartGlasses, Jul 2025 ("Manual" thread). (Groups.io archive)
- [ ] **Anti-slip ear hooks for the glasses: slide the opening of the ear hook in as far as it can go; they don't affect the electronics or the touchpad; take the ear hooks off before charging the glasses** — Chela Robles, SmartGlasses, 12 Aug 2025. (Groups.io archive) (Tested dancing around, bending down with her head down and jumping up and down — the glasses only slipped minimally and stayed on.)
- [ ] **To stop VoiceOver counting/speaking during a call through the glasses: three-finger double tap to toggle VoiceOver speech off (it doesn't turn VoiceOver off, just the speech); or swipe VoiceOver focus away from the time; or a single tap on the glasses' touch pad** — Jennie Facer, Monte Single, Mike Gurney, a commenter, SmartGlasses, 7 Aug 2025. (Groups.io archive) (Also: turn off HINTS in VoiceOver VERBOSITY to stop VoiceOver saying "double tap" when you touch an app — Dominique Farrell, 7 Aug 2025.)
- [ ] **To choose a glasses size as a blind buyer: go to a local glasses store (Sunglass Hut, LensCrafters, Target) and ask for help with size; or call Aira and ask an agent how the glasses look and fit** — Chela Robles, Vicki Ratcliffe, SmartGlasses, 12 Aug 2025. (Groups.io archive)
- [ ] **For a small, round face, a silicone strap that goes around the two stems holds the glasses in place** — Chela Robles, SmartGlasses, 6 Aug 2025. (Groups.io archive)
- [ ] **Clean the glasses with disposable wipes and the microfiber cloth it comes with — do not spray the glasses** — Chela Robles, SmartGlasses, 6 Aug 2025. (Groups.io archive)
- [ ] **The glasses come with no charging cable or charging brick — supply your own** — Chela Robles, SmartGlasses, 6 Aug 2025. (Groups.io archive)
- [ ] **To select a different voice on the glasses: turn screen recognition on first, then tap the radio button for the voice you want** — Amanda Heal, SmartGlasses, 13 Aug 2025. (Groups.io archive) (Alternative method: tap the play button before the radio button, select the voice, then Continue/save — Chela Robles, 13 Aug 2025.)
- [ ] **To find the glasses' software version: in the Meta AI app under About, the version shows as a long number (starting "56...") with a button at the end — double-tap the button to hear the version (e.g. 17.2)** — Cathy Boynton, SmartGlasses, 15 Aug 2025. (Groups.io archive) (Troy Burnham: tapping "update" in the app under your glasses is the update for the glasses — if it says they are up to date, they are — Sieghard Weitzel, 15 Aug 2025.)
- [ ] **When asking a Be My Eyes volunteer to read a package: hold it up on the left side (the camera side), about 6 inches from your face, so the volunteer can identify the details; the volunteer can also freeze the image and zoom in on their smartphone, though not all volunteers know this** — Ibrahim Gucukoglu, SmartGlasses, 14 Aug 2025. (Groups.io archive)
- [ ] **To read Meta AI answers on a Braille display: ask the question, then in the Meta app navigate to the history tab and read the questions and answers on the Braille display** — Brian Manning, Vision Ireland, 22 Aug 2025. (Groups.io archive)
- [ ] **To check if your glasses have Live AI, try "hey meta, start live ai"** — Monte Single, SmartGlasses, 27 Aug 2025. (Groups.io archive)
- [ ] **If the Meta AI app won't let you create an account on a BlindShell 3, set up the account on a PC instead — get a PIN code, put it in, get a profile link** — Marvin Hunkin, SmartGlasses, 29 Aug 2025. (Groups.io archive)
- [ ] **If the glasses cut out / the Bluetooth connection is lost: restart by switching the power switch back toward your neck, wait a few seconds, switch it back on toward your head, then wait for the second set of three beeps confirming the Bluetooth connection** — Chela Robles, SmartGlasses, 4 Sep 2025. (Groups.io archive)
- [ ] **Keep the phone out of a back pocket — the glasses may not work with the phone in a back pocket** — Chela Robles, SmartGlasses, 4 Sep 2025. (Groups.io archive)
- [ ] **If Live AI won't give you the menu, shut it off and get Meta to take a photo of the menu and read what it can** — Tessa, SmartGlasses, 13 Sep 2025. (Groups.io archive)
- [ ] **To find notifications in the Meta AI app: tap the bottom right corner ("Devices"), then swipe once left to "Activity"** — Kenneth Semien Sr., SmartGlasses, 12 Sep 2025. (Groups.io archive)
- [ ] **To play specific music, subscribe/connect a music app — Amazon Music (Alison) or Apple Music (Donna Goodin); Meta should prompt you to connect the app the first time you ask it to play something** — Alison (CJ & AA May) and Donna Goodin, SmartGlasses, 11 Sep 2025. (Groups.io archive)
- [ ] **To connect a calendar: Meta AI app > profile icon > App connections > connect Calendar** — Android Central, 9 Sep 2025, via David Goldfield, SmartGlasses, 10 Sep 2025. (Groups.io archive)
- [ ] **To make the volume louder on Oakley: swipe forward toward the eye along the touchpad** — Tessa, SmartGlasses, 2 Oct 2025. (Groups.io archive)
- [ ] **The touchpad is closer to the eye, around the temple, not near the ear** — Tessa, SmartGlasses, 2 Oct 2025. (Groups.io archive)
- [ ] **To avoid the shared videos on the updated Meta AI app home screen, switch to the chat screen — it resembles the old home screen** — Tessa, SmartGlasses, 30 Sep 2025. (Groups.io archive)
- [ ] **To delete home-screen videos/photos individually: double-tap the item, swipe back to "MORE INFO" and swipe to "DELETE"** — Dominique Farrell, SmartGlasses, 30 Sep 2025. (Groups.io archive) (Conflicting: Tessa and a commenter report no delete option — double-tapping plays the video, and the "More" button offers only Hide, Block, Report.)
- [ ] **In the updated Meta AI app, the menu button is in the top-left corner and settings is at the bottom after your list of questions to Meta** — Tessa, SmartGlasses, 27 Sep 2025. (Groups.io archive)
- [ ] **Settings can be found in Devices in the updated Meta AI app** — Dean Steacy, SmartGlasses, 27 Sep 2025. (Groups.io archive)
- [ ] To delete history: glasses settings > "Glasses Privacy" > "Voice Activity Log" — press "Delete All" or view all activity — Kayla Bentas, SmartGlasses, 12 Oct 2025. (Groups.io archive)  Earle Zwicker's steps — Devices tab at the very bottom right, device settings, the "security and privacy" heading, "glasses privacy", "voice activity", and near the top the "delete all" option, double-tap on that. Tom Behler asks whether this is different from deleting photos and AI history, since he has separate instructions for each process. (Groups.io archive)  Earlier instance — Sieghard Weitzel, SmartGlasses, 7 Jun 2025: Meta AI app → Profiles and Settings → tap your glasses → "Privacy and Security" → "Glasses Privacy" → Voice Activity Log; shows all recordings and pictures; a "delete all" button near the top deletes all voice recordings and images. (Groups.io archive)
- [ ] To delete all prompts: upper right corner profiles and settings > settings > data and privacy — delete all prompts; can also adjust the privacy settings to keep all information on the phone — Jody Ianuzzi, SmartGlasses, 12 Oct 2025. (Groups.io archive)
- [ ] Use the flashlight on your phone if you don't want to turn the lights on — Tessa, SmartGlasses, 8 Oct 2025. (Groups.io archive)
- [ ] To play cards: train the AI to a grid pattern matching your solitaire game, then ask the AI which card is in the grid location — David Chittenden, SmartGlasses, 9 Oct 2025. (Groups.io archive)
- [ ] For cribbage: ask the glasses to read the six cards in your hand from left to right, speaking the number or letter with the suit — Marcia Wick, SmartGlasses, 9 Oct 2025. (Groups.io archive)
- [ ] For canasta: ask what is in a particular row and how many of a particular card are in that row — Lana (Lana & Don), SmartGlasses, 9 Oct 2025. (Groups.io archive)
- [ ] Turn the volume down when playing cards or others will hear what you have — Lana (Lana & Don), SmartGlasses, 9 Oct 2025. (Groups.io archive)
- [ ] Aira on Meta glasses: before calling Aira, go to the option to customize the call and enable the Meta Glasses option; once the call is connected on the phone, the agent sends a WhatsApp link — in WhatsApp double-tap Join, then double-tap the camera button on the glasses to route the camera from the phone to the glasses; double-tap the Leave Call button in WhatsApp after the task is completed — David Goldfield, SmartGlasses, 15 Oct 2025. (Groups.io archive)
- [ ] When Live AI misses something, turn your head and ask "What about now?" / "And now" / "What about here" — responses then focus on the signs the camera picks up — a commenter, SmartGlasses, Oct 2025 (farmer's market: asked "Do you see any signs on any of the booth", first reply no, then after turning his head, "Yes, I see a sign, it says Healthy Hug's produce"). (Groups.io archive)
- [ ] To check which generation/model you have: Meta AI app under About gives the model number, serial number, colour and other information (John Harden, 13 Oct 2025); the receipt should say which model was purchased (Monte Single, 13 Oct 2025); the extended warranty invoice says the generation (Cathy Boynton, 14 Oct 2025). (Groups.io archive)
- [ ] To wake the glasses: say "hey meta" instead of touching the right arm — Rajiv Shah, SmartGlasses, 11 Oct 2025. (Groups.io archive)
- [ ] To check the case battery: plug the case into the USB port — the app shows both the glasses charging status and the case charging status — Rajiv Shah, SmartGlasses, 11 Oct 2025. (Groups.io archive)
- [ ] To get cooking instructions off a box: first ask "do you see the cooking instructions on this box (or package)?" — keep asking after moving the package until it finds them; then ask it to read the cooking instructions verbatim — a commenter, SmartGlasses, 3 Nov 2025. (Groups.io archive)
- [ ] Make sure the glasses take a photo by saying "Look at this" or "What's this" — a commenter, SmartGlasses, 3 Nov 2025. (Groups.io archive)
- [ ] Say "Look and read the box" — cooking directions are sometimes on the edge or side of the box, not the front or back — Marty Hutchings, SmartGlasses, 3 Nov 2025. (Groups.io archive)
- [ ] If the glasses keep giving the same wrong answer, interrupt the AI and don't let it finish; or ask the time and then go back to the original question — a commenter and Mike Gurney, SmartGlasses, 3 Nov 2025. (Groups.io archive)
- [ ] Make sure the lighting is very good — "really makes a difference" — Frida Aizenman, SmartGlasses, 3 Nov 2025. (Groups.io archive)
- [ ] To read a restaurant menu: take a picture and go to the photo app to read it — Frida Aizenman, SmartGlasses, 3 Nov 2025. (Groups.io archive)
- [ ] For live translation: select the language in the Meta AI app well in advance — the language pack has to download first; test it first with someone who speaks the language — Sieghard Weitzel, SmartGlasses, 10 Nov 2025. (Groups.io archive)
- [ ] Live translation: the glasses listen to the other person and translate via the speakers so you hear the English translation; your reply appears translated in the Meta AI app on your iPhone — show them the phone, or tap the button to have it read aloud in their language — Sieghard Weitzel, SmartGlasses, 10 Nov 2025. (Groups.io archive)
- [ ] Press and hold the Capture button on top of the right temple until you hear a tone to start a video recording; another tone sounds when the 3 minutes are up and the video ends — Marty Hutchings, SmartGlasses, 8 Nov 2025. (Groups.io archive)
- [ ] To make calls: (1) iPhone connected to the Meta View app (v207.0.0.1) — Profile and settings > Device Setting > select Wayfarer > Experiences > Communications > "calling, messaging and sharing" should say "phone connected" (tap to connect if not); (2) iPhone Settings > Bluetooth — glasses listed under My Devices; (3) Meta View app permissions — contacts full access, Bluetooth on — Brian K, SmartGlasses, 5 Mar 2025. (Groups.io archive)
- [ ] iPhone Settings > Bluetooth, glasses > More Info — turn on everything there regarding contacts; Meta View app > Settings > Communications — make sure the phone says it is connected — a commenter, SmartGlasses, 5 Mar 2025. (Groups.io archive)
- [ ] Say "Hey Meta, call [name], using iPhone" to differentiate from a WhatsApp or Messenger call — Brett C., SmartGlasses, 5 Mar 2025. (Groups.io archive) (Conflicting: Sieghard Weitzel says the qualifier is unnecessary — all calls go via the iPhone anyway; Brian K says no need to say "call John Doe's iPhone", just "call John Doe".)
- [ ] To raise call volume: swipe your finger from your ear to the front of the glasses on the right arm (John Harden, 8 Mar 2025); or turn the volume up on the phone itself (Steve Cook, 8 Mar 2025; Truie Davis, who uses hearing aids). (Groups.io archive)
- [ ] If the Meta glasses don't read something, fall back to the Seeing AI short text channel or Be My Eyes using the Be My AI mode — Sieghard Weitzel, SmartGlasses, 4 Nov 2025. Seeing AI short-text how-to: open Seeing AI (it defaults to the short text channel), point the iPhone at the text and it starts reading; it reads continuously, so keep a steady hand — if you move the phone it may restart; for longer text, put the phone on the page, lift it about 10 inches above the paper, and once it starts reading, move it off to the side and lay it down camera-down so it reads the entire text — Les, SmartGlasses, 4 Nov 2025. (Groups.io archive)
- [ ] Say "Hey Meta, answer call" to answer a call; hang up by tapping the right arm or asking Meta to end the call — Lana (Lana & Don), SmartGlasses, 11 Nov 2025. (Groups.io archive)
- [ ] Say "Hey Meta, read me my message" to have text messages read — Marty Hutchings, SmartGlasses, 12 Nov 2025. (Groups.io archive)
- [ ] To share the glasses' audio when demonstrating: use a wired lav mic to capture the sound from the glasses (Carrie Morales, 13 Nov 2025); or a small wireless mic clamped to the right arm by the speaker, with a speaker to amplify it (John Harden, 14 Nov 2025 — offered the package for $40 including shipping). (Groups.io archive)
- [ ] Kludgy audio-sharing workaround: a second device (e.g. an iPad) with earbuds, recording while wearing the glasses — Frank Ventura, SmartGlasses, 13 Nov 2025. (Groups.io archive)
- [ ] Double-tap the right arm to answer an incoming call — Steve Nutt, SmartGlasses, 11 Nov 2025. (Groups.io archive)
- [ ] If the glasses will not call a number, call it from the phone's contact app and still take the call on the glasses; put frequently-called numbers in Favourites so they are easy to get to — Shaz (Canberra), SmartGlasses, 11 Nov 2025. (Groups.io archive)
- [ ] Give the Meta glasses access to everything in Bluetooth settings, then "Hey Meta" dialing works — Marty Hutchings, SmartGlasses, 25 Nov 2025. (Groups.io archive)
- [ ] For small objects, pick up the item and say "hey meta what am I holding" rather than pointing at it — Tessa, SmartGlasses, 24 Nov 2025. (Groups.io archive)
- [ ] If pairing is lost, try completely shutting down the phone and starting it back up — that sometimes fixes Bluetooth issues — a commenter, SmartGlasses, 15 Dec 2025. (Groups.io archive)
- [ ] Allow 5–7 minutes for a firmware update; progress rises quickly then slows dramatically near the end; plug the charging case in so everything links — Tom Behler, SmartGlasses, 9 Dec 2025. (Groups.io archive)
- [ ] Turn on automatic updates so the glasses update by themselves — Les, SmartGlasses, 10 Dec 2025 (Charlene Ota confirms hers are on). (Groups.io archive)
- [ ] At Aira-partnered US airports, an Aira agent can guide you anywhere in the airport — Chris Judge, SmartGlasses, 16 Dec 2025. (Groups.io archive)
- [ ] Belt-clip case that fits Meta Ray-Ban Wayfarer and Oakley HSTN: Nite IZE Clip Case Hardshell XL — rigid, industrial-looking, hangs vertically off a belt (not stylish Italian leather) — Frank Ventura, SmartGlasses, Dec 2025. (Groups.io archive)
- [ ] The Meta Ray-Ban case fits in a $21 Amazon waterproof wheelchair pouch (three adjustable bands across the back, neck strap, four zipped pockets) — Becky Frankeberger, SmartGlasses, Dec 2025. (Groups.io archive)
- [ ] If Audible will not respond on the glasses, start the book on the phone with the glasses connected — Donna, SmartGlasses, 2 Jan 2026. (Groups.io archive)
- [ ] After dark: a headlamp (from camping/automotive stores) held slightly off to the side, a couple of inches over the item, lights it up enough for Meta to identify it without glare; a 60 watt bulb may be adequate; a high-intensity desk lamp means bringing items to the lamp — Monte Single, Les and Tessa, SmartGlasses, 4–5 Jan 2026. (Groups.io archive)
- [ ] Leaving the glasses on in the case provides automatic updates as they become available, as long as you have the Meta app — Michael Hingson, SmartGlasses, 2 Jan 2026. (Groups.io archive)
- [ ] Reading documents is one page at a time — "hey meta, look and read this page"; sufficient light is needed for the image to be captured — Monte Single, SmartGlasses, 26 Dec 2025. (Groups.io archive)
- [ ] Tap and hold on the touchpad to issue commands without having to say "Hey Meta" — TaraPrakash, SmartGlasses, 27 Dec 2025. (Groups.io archive)
- [ ] Pairing: the pairing button is a faint indent just above the charging port on the back of the case; press and hold for about 5 seconds to start pairing mode; in the Meta AI app go to Devices > Add device and follow the instructions; you may need a Meta account set up first — Tessa and Dominique Farrell, SmartGlasses, 19 Jan 2026. (Groups.io archive)
- [ ] If you can hear the glasses talking while they are still in the case, they are probably already paired — take them out and put them on, then look for them in the app — John Harden, SmartGlasses, 19 Jan 2026. (Groups.io archive) (Also: close the case latch when the glasses are in the case — it may complete a circuit.)
- [ ] You do not need the capture button at all to get a description — say "Hey Meta, look and tell me…" and the glasses take the picture automatically; Meta may ask "Take a picture?" — answer Yes; photos taken with the capture button go to the camera roll, while voice-requested photos are processed by Meta for information — Marty Hutchings, Sieghard Weitzel, Tessa and Steve, SmartGlasses, 18–20 Jan 2026. (Groups.io archive)
- [ ] Meta automatically exports photos taken with the capture button to the phone's camera roll when connected to Wi-Fi — but check the setting after changing phones: it was off after Frida Aizenman moved from an iPhone SE (2nd gen) to an iPhone 16E and had to be turned back on — Tessa and Frida Aizenman, SmartGlasses, 18–19 Nov 2025. (Groups.io archive) (Alternative: in the Meta app, "Import Media" imports all your photos to the phone — Steve Nutt, 19 Nov 2025.)
- [ ] To navigate the Meta AI app with a screen reader, open the app and flick left to find Menu — Frida Aizenman, SmartGlasses, 18 Nov 2025. (Groups.io archive)
- [ ] On iOS, an unlabeled button in the Meta AI app can be labelled by swiping to it and doing a two-finger tap and hold, then typing a label — a commenter, SmartGlasses, 14 Jan 2026. (Groups.io archive) (Workaround for the unlabeled-tabs problem — see §14.)
- [ ] If the in-app user guide does not appear on first opening the Meta AI app, use the Meta Help Center — "Get started with AI glasses" and the Accessibility headings (Be My Eyes volunteer calls, detailed responses, vision accessibility settings) — Sieghard Weitzel, SmartGlasses, 12 Jan 2026. (Groups.io archive)
- [ ] If setup fails, try a sunglasses shop (e.g. Sunglass Hut) or an optician (e.g. Specsavers) to get the glasses set up — Lana, SmartGlasses, 20 Jan 2026. (Groups.io archive)
- [ ] Pill bottles: use standard mode — "look and read this label" — and place the vial on a fixed surface; remember the camera is on the left; ask "what does this bottle say" rather than "what is this prescription" (the latter triggers a medical-advice refusal) — Paula Kilburn / Frank Ventura, SmartGlasses, 11 Feb 2026. (Groups.io archive)
- [ ] Customize the tap-and-hold gesture: Meta AI app > glasses settings > Customize controls > Touchpad — choose what tap-and-hold does (Meta AI is the default; it can also start Apple Music); press-and-hold the touchpad invokes the AI without saying "Hey Meta" — TaraPrakash, SmartGlasses, 2 Feb 2026. (Groups.io archive)
- [ ] Volume: on the right side of the glasses, swipe toward the glasses from your right ear to turn the volume up (opposite direction to turn it down) — William James, SmartGlasses, 2 Feb 2026. (Groups.io archive)
- [ ] Update path: Meta AI app > your glasses' name > Settings > Update — Dominique Farrell, SmartGlasses, 23 Feb 2026. (Groups.io archive)
- [ ] To share the glasses' audio when demonstrating: clip a small microphone to the earpiece/arm and route it to a second device — e.g. a DJI Mic Mini ($79) with the Just Press Record app ($6.99) on iPhone, or a small speaker with a 3mm jack — Merv / John Harden, SmartGlasses, 6–7 Mar 2026. (Groups.io archive)  earlier methods from this thread — a wired lav mic to capture sound from the glasses (Carrie Morales, 13 Nov 2025); a small wireless mic clamped to the right arm by the speaker, with a speaker to amplify it (John Harden, 14 Nov 2025); an iPad with earbuds recording while wearing the glasses (Frank Ventura, 13 Nov 2025). (Groups.io archive)
- [ ] Amazon vendors sell charging cables that let you use the glasses while plugged into a power source (battery or charger) — Frank Ventura, SmartGlasses, 3 Feb 2026. (Groups.io archive)
- [ ] Pairing a new pair: open the Meta AI app, tap Devices (bottom right), then Add new device (top right) — the app walks through the steps; the pairing button is on the back of the case near the charging port, flush with the case material so it is hard to find but presses in — Jody Ianuzzi, SmartGlasses, 16 Apr 2026. (Groups.io archive)  corroborated and made more precise — Tessa, 19 Jan 2026, describes it as a faint indent just above the charging port; Dominique Farrell, 19 Jan 2026: press and hold about 5 seconds. Also: the same button pairs to a new phone (Steve, 29 Nov 2025) and is used if pairing does not start on taking the glasses out of the case (a commenter, 29 Nov 2025). (Groups.io archive)
- [ ] Pairing: take the glasses out of the case and put them on, so you can hear what they are doing during setup — John Harden, SmartGlasses, 16 Apr 2026. (Groups.io archive)
- [ ] "Hey Meta, factory reset" (requires confirmation) and "Hey Meta, power off" — to power back on, use the sliding switch inside the left arm near the hinge; with a fingernail, move it forward toward the lens; if it is already forward, slide it back to off, then on again — John Harden's reposted command list, SmartGlasses, 16 Apr 2026. (Groups.io archive)
- [ ] Note: in listening mode the glasses last about seven hours; the case stores power after the charging cable is disconnected and recharges the glasses unplugged (e.g. in a car or plane, or during a rest break) — John Harden's reposted command list, SmartGlasses, 16 Apr 2026. (Groups.io archive)
- [ ] Be My Eyes: the glasses' camera is on the left side — bear that in mind when showing objects to a volunteer; double-tap the capture button to toggle camera, microphone and speakers between the glasses and the phone; volunteers cannot initiate the toggle or zoom, but can take a picture through the app to zoom; end the call by double-tapping the touchpad on the right arm — John Harden's reposted command list, SmartGlasses, 16 Apr 2026. (Groups.io archive)
- [ ] Sorting mail: say "Look and read" fresh for each envelope — the word "look" prompts a new picture — Tessa / Frank Ventura, SmartGlasses, 27–28 Mar 2026. (Groups.io archive) (With the Aira AI beta bot, pause a few seconds between envelopes or it repeats the previous address — Scott Marshall, 28 Mar 2026.)
- [ ] Using Meta glasses with Envision Ally: get the public beta of the Ally iOS app via TestFlight, then Ally Settings > Connections > Meta glasses; the Android Ally app does not yet support it — Tom, SmartGlasses, 27 Mar 2026. (Groups.io archive)
- [ ] Find the slide switch: it is inside the left arm near the hinge — slide toward you to turn the glasses off, toward the hinge to turn them on — Les / Marty Hutchings, SmartGlasses, 24 Apr 2026. (Groups.io archive)
- [ ] Check the battery level in the Meta AI app under Menu > glasses (state of charge); note the levels show only just after putting the glasses back in the case — Ernie Mulligan thread (Shaz, Canberra), SmartGlasses, 24 Apr 2026. (Groups.io archive)
- [ ] Wake the glasses without "Hey Meta": turn off the "Hey Meta" wake word in settings (also saves battery, since the microphone no longer always listens), then touch and hold the touchpad until the chime, then speak — Tom M, SmartGlasses, 19 Apr 2026. (Groups.io archive)
- [ ] Start OOrion by saying "OOrion, what do you see?" — it prompts you to move your head from side to side; say "OOrion stop" to stop it — Jeff Kenyon, SmartGlasses, 12 Apr 2026. (Groups.io archive)
- [ ] Try OOrion "find" commands — "OOrion, I'm looking for [my guide dog / a black Tesla]" — beeps guide you, getting faster as you get closer — Heidi, SmartGlasses, 12 Apr 2026. (Groups.io archive) (The Tesla version is untried.)
- [ ] Try OOrion for traffic-light changes while walking (green → yellow → red) — Jeff Kenyon, SmartGlasses, 10 May 2026. (Groups.io archive)
- [ ] Try OOrion around the house to spot areas needing cleaning or decluttering — Jeff Kenyon, SmartGlasses, 10 May 2026. (Groups.io archive)
- [ ] Note: when reading a book page by page, the glasses may re-read the previous page — try saying "Hey Meta, look and read" fresh each time and listen for the camera snap, or say "Hey stop", refocus and ask again — pgaeyre / Ibrahim Abedrabbo, SmartGlasses, 12–13 May 2026. (Groups.io archive)
- [ ] Note: a power-on reset — shut the glasses down with the left-arm switch, hold the capture button down, switch the glasses back on, then release the capture button (Meta support's instructions when glasses would not turn on); sometimes needs repeating — Tessa, SmartGlasses, 4 May 2026. (Groups.io archive)  an earlier instance, 19 Apr 2026, with the detail that the button to hold is on the right earpiece — Annette Carr, SmartGlasses, 19 Apr 2026. (Groups.io archive)
- [ ] Note: if call audio comes through the phone speaker instead of the glasses on Messenger/WhatsApp/Be My Eyes/Aira calls, try iOS Call Audio Routing set to Bluetooth — Sree, SmartGlasses, 25 May 2026. (Groups.io archive) (Unverified fix.)
- [ ] Ask whether there is a dog ahead while walking with a guide dog (reported to work at 30+ feet) — and note Live AI will not alert you unprompted; ask it, or use OOrion for a running commentary — Heidi / Tessa, SmartGlasses, 10–11 Jun 2026. (Groups.io archive)
- [ ] Try ScribeMe Beta for a directional sign with arrows and for identifying your Lyft car — Jeff Kenyon, SmartGlasses, 11 Jun 2026. (Groups.io archive)
- [ ] Historical report (2 Jun 2026, before Meta v28): built-in navigation sometimes gave a distance and then went silent. Retest current turn-by-turn guidance and note whether this older failure still occurs — Ibrahim Abedrabbo, SmartGlasses. (Groups.io archive)
- [ ] Try "Hey Meta, look and read this info" / "Hey Meta, look and read directions" for cooking instructions on a box — note that the glasses sometimes invent a wrong temperature/time instead of saying they cannot see the instructions — Troy Burnham / Monte Single, SmartGlasses, 1 Jun 2026. (Groups.io archive)
- [ ] Frozen-meal box orientation tip: put the box on the table long side left-to-right, feel for the flap edge at the ends — if the flap edges are on the bottom you are looking at the front; turn the box over, the cooking directions are usually on the back — Monte Single, SmartGlasses, 25 Jun 2026. (Groups.io archive)
- [ ] Note: the automatic battery-percentage announcement on putting the glasses on can disappear (e.g. after re-pairing/updating) and then occur only after a full power-off reboot — Tom Behler, SmartGlasses, 21 Jun 2026. (Groups.io archive)
- [ ] Historical plan note (23 Jun 2026): Meta One Premium was reported to include faster human support in the US/Canada (English only), with Conversation Focus at 3 hours/month free and 15 hours/month for Premium; basic glasses use did not require a subscription. Treat the names, prices and allowances as historical pending current confirmation.
- [ ] Ask how long a product can be safely stored while clearing out a cupboard — Tessa, SmartGlasses, 8 Jul 2026. (Groups.io archive)
- [ ] Ask Meta AI to read your emails aloud hands-free ("Recall Email", version 25.0 — not v26 as the announcement suggested; English, US and Canada only) — Meta version 26 announcement, SmartGlasses, 30 Jun 2026; corrected by Tom Behler, 19 May 2026 (Groups.io archive)
- [ ] Try in-call voice commands: mute, unmute, toggle camera and hang up hands-free while on a call (version 26) — Meta version 26 announcement, SmartGlasses, 30 Jun 2026. (Groups.io archive)
- [ ] Try changing the Meta AI voice rate (0.75×–1.75×) and voice: Meta AI app > glasses settings > Meta AI (Experiences) > Language and voice — the glasses must be on or settings are dimmed, and after choosing a voice you must also choose a speech sound range (HIGH/LOW etc.) and tap SAVE (top right) or the change does not stick — Troy Burnham / Joe Lonergan / a commenter, SmartGlasses, 25 Jun–1 Jul 2026. (Groups.io archive)  earlier instances — Jeff Kenyon, 4 Feb 2026 (could only hear samples, unable to change anything); the fix is to check the pitch/level before saving, then tap SAVE at the top right (a commenter, 4 Feb 2026); Dominique Farrell, 28 Jan 2026: the same — select the voice, check its pitch first, then Save. (Groups.io archive)
- [ ] Note: a Be My Eyes group call started from the glasses may connect to a random volunteer instead of the named member — start it from the phone app and double-press the capture button to move video to the glasses — Mary Rickert / Ernie Mulligan, SmartGlasses, 30 Jun 2026. (Groups.io archive)
- [ ] Subscription check: a 28 Nov 2026 SmartGlasses discussion says Meta and EchoVision both impose usage limits and that users may be notified when free allowances are exceeded, but it did not establish exact current tiers, prices or quotas. Check the current official plan pages before quoting a price or allowance. [Discussion](https://groups.io/g/SmartGlasses/message/6557).

## O. Further test points — Groups.io archive, pages 36–37 (Jun 2025)

- [ ] Start Live AI with "Hey Meta, start Live AI"; end it with "Stop Live AI" — no wake word needed during a session (Kayla Bentas; Bob Acosta, SmartGlasses, Jun 2025). Note: the Live AI voice was called Leah (Bob Acosta — verify before use). (Groups.io archive)
- [ ] Ask a targeted amount question: "Hey Meta, what is the amount owing on this bill?" (Monte Single, SmartGlasses, 18 Jun 2025). (Groups.io archive)
- [ ] Try Live AI as a running commentary while walking the dog — it praised cleaning up after the dog; note it hallucinated the dog pooping twice (Tessa, SmartGlasses, Jun 2025). (Groups.io archive)
- [ ] "Hey Meta, read this page" / "summarize this page" first, then ask for the full text (John Harden, SmartGlasses, 6 Jun 2025). (Groups.io archive)
- [ ] "Read word by word" to get an entire document read (Debbie, SmartGlasses, 6 Jun 2025). (Groups.io archive)
- [ ] Be My Eyes is the last item in the glasses' settings — tap it, Connect; it opens the app or app store, then permission/connection (Kayla Bentas, SmartGlasses, 18 Jun 2025). (Groups.io archive)
- [ ] VoiceOver shortcut to reach Be My Eyes in settings: 4-finger tap near the bottom jumps to the last element ("Detailed Responses"), then swipe left once to "Be My Eyes" (Sieghard Weitzel, SmartGlasses, 18 Jun 2025). (Groups.io archive)
- [ ] General iOS/VoiceOver tip (not Meta-specific): the "sheet grabber" is the little horizontal bar at the top of a pop-up sheet; VoiceOver focus lands on it; double-tap toggles the sheet height; in Voice Memos it is the only way to reveal pause/resume controls (Sieghard Weitzel, SmartGlasses, 20 Jun 2025). Or ignore it and swipe right to hear the sheet content, including the close button. (Groups.io archive)
- [ ] Ask specific questions — "What is on the kitchen floor? What is on the kitchen counter? What is on the stove? Is the fridge open?" — the answer is only as good as the question (Monte Single, SmartGlasses, 19 Jun 2025). (Groups.io archive)
- [ ] Try "Hey Meta, give me a detailed description of what the sky looks like" — different phrasing works differently (a commenter, SmartGlasses, 19 Jun 2025; the reply says "then Meadow will do that" — "Meadow" as written, possibly the user's chosen voice name). (Groups.io archive)
- [ ] To connect contacts: Meta AI app → Profile and Settings > Your Glasses > Communications; AND iPhone Settings > Bluetooth → Ray-Ban glasses → "More Info": turn on "Show Message Notifications" and "Sync Contacts"; ensure Phone Favorites, Phone Recents and All Contacts all say "selected" (answer to Lovette Yewchan, SmartGlasses, 18 Jun 2025). (Groups.io archive)
- [ ] Charge the case with any USB-C cable and charging block (e.g. a Victor Reader Stream block); allow 5–6 hours for a full charge; note the case's only full-charge indicator is a colour-changing light a blind user cannot see (Monte Single, SmartGlasses, 16 Jun 2025). (Groups.io archive)
- [ ] Before a cruise, check the ship's Wi-Fi price and tier: a cheap package may cover messaging only, not email/AI, and without Wi-Fi the glasses give nothing at all (John Harden; Alison May, £17/day; unnamed commenter, $5 vs $30 packages, SmartGlasses, 16–17 Jun 2025). (Groups.io archive)
- [ ] Ask the glasses what colour the case's battery-status light is (Brett C., SmartGlasses, 16 Jun 2025). (Groups.io archive)
- [ ] Case light colours: green = fully charged, orange = charging, red blinking = charging error (Monte Single, SmartGlasses, 16 Jun 2025). (Groups.io archive)
- [ ] Check the case battery in the Meta app: put the glasses in the case turned on, connected to the phone; Meta app → device settings → swipe right from the top: glasses name, glasses battery percent, and case status (full / medium / low / very low) (Dan TeVelde, SmartGlasses, 16 Jun 2025). (Groups.io archive)
- [ ] "Hey Meta battery" gives the glasses' battery percentage while wearing them (Dan TeVelde, SmartGlasses, 16 Jun 2025). (Groups.io archive)
- [ ] "Hey Meta, read this document. Word for word. Do not leave any words out" — Meta then always reads the entire document (a commenter, SmartGlasses, 15 Jun 2025). (Groups.io archive)
- [ ] "Hey Meta, read this from top to bottom" — usually results in Meta reading the entire text (Dan TeVelde, SmartGlasses, 16 Jun 2025). (Groups.io archive)
- [ ] "Hey Meta, look and read this page": remove the item from the envelope, unfold it, right hand holds the top right corner, left hand the bottom left corner (Monte Single, SmartGlasses, 15 Jun 2025). (Groups.io archive)
- [ ] Hold the paper in front of you a little below head level, tip your head toward the paper as if looking at it; do NOT move your head — the picture is taken all at once and you want the whole page in view (John Harden, SmartGlasses, 15 Jun 2025). (Groups.io archive)
- [ ] "Hey Meta stop" stops Meta reading (John Harden, SmartGlasses, 16 Jun 2025). (Groups.io archive)
- [ ] Envelope orientation tip: when taking a letter out of an envelope, the top of the envelope is the top of the letter — especially true with a window envelope (John Harden, SmartGlasses, 15 Jun 2025). (Groups.io archive) Earlier instance — John Harden, SmartGlasses, 3–5 Mar 2025: if the letter is upside down, try a blank sheet as a test, or bend the top-left corner of the paper as a marker; the envelope-flap trick also helps. (Groups.io archive)
- [ ] Don't press the capture button while asking a question — it takes a photo (double-press takes a video) and may interfere with the question (Tessa, SmartGlasses, 17 Jun 2025). (Groups.io archive)
- [ ] No need to press the button to take a picture before asking "What am I holding" / "Read the letter I am holding" / "What is in front of me" — say "Hey Meta", hear the listening sound, and ask; Meta may ask permission to take a picture, then just say yes (a commenter, SmartGlasses, 16 Jun 2025). (Groups.io archive)
- [ ] The two sounds are different and unrelated: pressing the button (a sound = you took a picture) vs saying "Hey Meta" (a sound = it's listening for a question) (a commenter, SmartGlasses, 16 Jun 2025). (Groups.io archive)
- [ ] Setup: download the Meta AI app first — the app walks you through setup; sign in with Facebook credentials if you have them (Andy, SmartGlasses, 14 Jun 2025). (Groups.io archive) The glasses alone do not do much without the MetaView app — it is the link between the glasses and the phone (Monte Single, SmartGlasses, 4 Mar 2025). (Groups.io archive)
- [ ] Leave the glasses on and in their case for installing updates; manual update via the app → Profile and Settings → glasses name; check app updates in the App Store → My Account → App Updates (a commenter, SmartGlasses, 14 Jun 2025). (Groups.io archive) Earlier instance — Dominique Farrell, SmartGlasses, 9 Mar 2025: Meta View app > glasses name > Updates; installing requires the glasses switched on and in the case. Tom Behler, 26 Feb–4 Mar 2025: check the App Store manually (My Account > upcoming updates, three-finger swipe down) even with automatic updates on. Auto-update reports conflict — Kitty Hevener says Meta View must be open and on Wi-Fi, Alison says the case plugged in with the app NOT open works. (Groups.io archive)  — tension: leaving them on in the case drains the case if the glasses go unused for a couple of weeks (janet gross, 2–3 times; Butch Bussen: they keep drawing a little current; Andy Baracco: the case battery keeps charging them until expended). If you won't use them for a while, turn them off first (Monte Single; Tom). Routes: Meta View > Settings > Your Glasses > Update to check manually and check automatic updates are on (Sieghard Weitzel); Meta View > Settings > General > Software Updates > manual updates; the very first button in Settings turns on automatic updates (John Harden); the glasses say the firmware version aloud, but John couldn't find it in settings (Dave Clement, SmartGlasses, 25 Feb 2025). (Groups.io archive)
- [ ] The case pairing button is very flush and hard to feel, near the charging port on the back of the case; unless you do the Bluetooth pairing, nothing else happens (a commenter, SmartGlasses, 14 Jun 2025). (Groups.io archive)
- [ ] The on/off control is a SWITCH, not a button — inside the left arm, push toward the front for on, toward the back for off (John Harden, SmartGlasses, 14 Jun 2025). (Groups.io archive)
- [ ] Capture button: press for a photo, press and hold for video, double-press during a WhatsApp/Messenger video call to switch the call to the glasses camera (John Harden, SmartGlasses, 14 Jun 2025). (Groups.io archive) The button is a physical button, not a touchscreen tap — press twice quickly (press, release, press, release); it feels like a small raised horizontal line on top of the right-hand eye frame, on the upper side of the right arm; the two presses must land in the exact same spot (Sieghard Weitzel, Chris Judge, Albert, Vicky Vaughan, Tessa, SmartGlasses, 4 Jun 2025). When the other person answers a video call they first see the phone camera, then the double-press switches to the glasses camera (Butch Bussen, 4 Jun 2025). (Groups.io archive)
- [ ] "Hey Meta, check battery" — ask while the glasses are talking to check the battery (a commenter, SmartGlasses, 14 Jun 2025). (Groups.io archive)
- [ ] If Meta doesn't start when you unfold the glasses: turn off with the left-arm switch, hold the capture button, turn on with the switch, release the capture button (Tessa, SmartGlasses, 14 Jun 2025); OR simply fold the glasses and unfold them again — works every time for one user (a commenter, 15 Jun 2025). (Groups.io archive)
- [ ] If several commands in a row make the glasses stop responding: say "cancel", wait a few seconds, then "Hey Meta" again (a commenter, SmartGlasses, 15 Jun 2025). (Groups.io archive)
- [ ] "Hey Meta" should be followed by a couple of beeps meaning Meta heard you; if you hear nothing, Meta can't hear you — swipe the right arm toward the lens a couple of times (Kevin, SmartGlasses, 14 Jun 2025; flagged: the claim that swiping "increases Meta's ability to hear" is unverified — it raises volume). (Groups.io archive)
- [ ] Meta app → Profile and Settings → device name → Media → "automatically import media" (imports capture-button and "Meta take a picture" photos/videos to the iPhone photo library; photos Meta takes when answering questions are NOT imported) (Tessa, SmartGlasses, 16 Jun 2025). (Groups.io archive)
- [ ] When the glasses are folded up properly they are turned off and "don't record anything and they don't take pictures" — fold them and hook them over the front of your shirt, or put them in the pouch/case to recharge, and only grab them when you want to use them instead of your phone (a commenter; Debbe Gabe, SmartGlasses, 6–8 Jun 2025). (Groups.io archive)
- [ ] If the glasses suddenly stop responding to commands: check Meta AI app → Profile and settings → glasses connected to iPhone; Bluetooth on; iPhone nearby (or shared Wi-Fi at home — the glasses won't do much without the phone connection) (Sieghard Weitzel, SmartGlasses, 11 Jun 2025). (Groups.io archive)

## P. Further test points — Groups.io archive, pages 38–41 (Mar–Jun 2025)

- [ ] It must be a VIDEO call — say "make whatsapp video call" / "make whatsapp video call to [name]"; only once the call is connected, double-press the capture button (Monte Single, SmartGlasses, 4 Jun 2025). The other person must have WhatsApp and be in your phone contacts (John Harden, SmartGlasses, 1 May 2025). (Groups.io archive) (Note: this conflicts with the audio-call route also listed in this checklist — start an audio call, then double-tap to share the camera view.)
- [ ] Test the glasses away from home Wi-Fi before a demonstration — walk far enough outside that the phone is not on Wi-Fi (John Harden, SmartGlasses, 19 May 2025). (Groups.io archive)
- [ ] Set a Soundscape beacon/marker for a turn-off with no physical clue (Alison, SmartGlasses, 20 May 2025). (Groups.io archive)
- [ ] Translation — double-tap on translation to pick the language (Spanish/Italian/French); only one language pair at a time (Kayla Bentas, SmartGlasses, 4 May 2025; Robin East, SmartGlasses, 17 Mar 2025). (Groups.io archive)
- [ ] Activate Shazam and other features the first time while on Wi-Fi (Kayla Bentas, SmartGlasses, 4 May 2025). (Groups.io archive)
- [ ] Hold the case button (back of case, just above the charging port) 3–4 seconds to put the glasses in pairing mode (John Harden, SmartGlasses, 1 May 2025). (Groups.io archive) (Other items in this checklist give about 5 seconds for the same step.)
- [ ] Travel — the glasses need a data plan (SIM) on the iPhone to work away from Wi-Fi when travelling (Paula Kilburn, SmartGlasses, 1 Apr 2025). (Groups.io archive)
- [ ] Early Access — sign up at https://www.meta.com/smart-glasses/early-access-program/ with the glasses' serial number; Early Access then appears in Meta View under Settings near the bottom, just above Account and below Legal and Safety, after a few days or a week or two (Sieghard Weitzel, SmartGlasses, 16 Mar 2025). (Groups.io archive)
- [ ] WhatsApp video-call manual route if the voice command fails — WhatsApp app → Calls tab → new call → select the recipient → accept → tap the camera to switch to the glasses camera (a commenter, SmartGlasses, 15 Mar 2025). (Groups.io archive)
- [ ] Case LED code (Alison, SmartGlasses, 13 Mar 2025): empty case — fully charged green solid, not fully charged orange solid, low battery orange blinking; glasses in case — pairing blue blinking → blue solid, fully charged green solid, charging orange solid, charging error red blinking, auto-shutdown red blinking, incoming call white blinking, turning on white pulsing → green solid, taking a picture 1 white blink, during video call/streaming white solid. (Groups.io archive)


## Q. Further test points — Groups.io archive, pages 42–43 (Feb–Mar 2025)

- [ ] Away from home, if Meta says to connect to the internet: check iPhone Settings > Apps > MetaView — cellular data and local network on (Butch Bussen, SmartGlasses, Feb–Mar 2025); other users report the glasses just work through the phone with no hotspot needed — conflicting reports, so test before relying on it. (Groups.io archive)
- [ ] Orientation check: if Meta says the text 'is not in a language that I can read', the page may be upside down or sideways — spin it and retry (Angelo, SmartGlasses, 4–6 Mar 2025); or ask 'is this text readable, is this text oriented correctly?' (Tessa). But Monte Single found Meta always says 'not upside down' whether the page is or not — verify by another route. (Groups.io archive)  — also: ask 'is the text upside down?' — Dave Clement, SmartGlasses, 28 Feb 2025, found that when Meta says it can't read the text it has reliably answered whether it was upside down; then ask it to 'read top to bottom' for a full page. (Groups.io archive)
- [ ] Double-tap the capture button quickly — like a double-tap on the iPhone, with no pause between taps; pausing between taps does not switch the camera on a Messenger video call (Carla, SmartGlasses, 1–2 Mar 2025). (Groups.io archive)
- [ ] PiccyBot workflow: download the PiccyBot app and complete registration; send a WhatsApp message to PiccyBot; close WhatsApp, open Meta View, take a photo; tell it to send the photo to WhatsApp; when asked who, flick down to PiccyBot and double-tap; close Meta View, open WhatsApp — PiccyBot replies in about a minute with the photo and a description (Alison, SmartGlasses, 28 Feb–2 Mar 2025). (Groups.io archive)
- [ ] Camera is top left of the frame, button on the right — orient items more toward the left than the middle or right (Sieghard Weitzel; Caroline, SmartGlasses, Mar 2025); with Skylar, bring items right up to the glasses then back off only about 2 inches (Vicky Vaughan). (Groups.io archive)
- [ ] Zoom call: join via the Zoom app or an emailed link, swipe/trace to Join Meeting, double-tap, enter the meeting ID, hear the password prompt; listen through the glasses, video via the iPhone camera on a stand facing you — the glasses camera faces away and cannot show you (Belle Mills, SmartGlasses, 2–4 Mar 2025). (Groups.io archive)
- [ ] If Meta reads only a line or two of a letter, ask 'Hey Meta do you see anything else' — sometimes it gets another line or two (janet gross, SmartGlasses, Feb–Mar 2025). (Groups.io archive)
- [ ] Messaging setup: Meta View > Device settings > Communication — connect Phone, Messenger and other messaging apps (Paula Kilburn, SmartGlasses, 4 Mar 2025). (Groups.io archive)
- [ ] Setup Wi-Fi tip: during setup, connect to the 'Meta' network the glasses create; it then connects to your actual network (Caroline, SmartGlasses, 27 Feb–8 Mar 2025). (Groups.io archive)  — janet gross, SmartGlasses, Feb 2025, was confused by the same thing: the glasses said three downloads were waiting and offered a network to connect to, but she declined it because it was not her network or her Wi-Fi address (page-45 listing snippet only — the full topic page timed out and was not retried). (Groups.io archive)
- [ ] New Meta View layout (3 tabs: Devices, History, Activity/Notifications) — on iOS VoiceOver, swiping misses items; swipe back left to read them (Caroline, SmartGlasses, Feb–Mar 2025). (Groups.io archive)
- [ ] Aira via WhatsApp video call: have the Aira agent connect through a WhatsApp video call — there is no direct Aira integration (Justin Williams, SmartGlasses, 4 Mar 2025). (Groups.io archive)

## R. From the Groups.io archive, Feb–Mar 2025 (page 44)

- [ ] Pairing button, found by touch — put a finger right on the USB port on the charging case, slowly move backward and up, feel a little indentation, press that button in with the phone close; hold for a few seconds until you hear something like 'connecting' or 'Meta Ray Ban'; have the glasses on and the power button on, listen very closely (janet gross, SmartGlasses, 26 Feb 2025). (Groups.io archive)
- [ ] Charge the glasses in the case at least once a week whether or not you use them (Andy Baracco, SmartGlasses, 26 Feb 2025) — the charge dissipates somewhat when the glasses are in the case, and the case battery keeps charging them until expended. If you won't use them for a period of time, turn them off before putting them in the case and all will be well (Monte Single; Tom). (Groups.io archive)
- [ ] Order a USB-C charging cord and adapter at the same time as the glasses — they don't come in the box (Vicky Vaughan, SmartGlasses, 25 Feb 2025). The cord plugs into the case only, never directly into the glasses; the case itself needs charging (tiny port in the middle of the bottom edge of the closing flap). A full case charge is good for charging the glasses 4 times (Monte Single). No wall adapter needed if you have a computer — any USB-C cord into a computer USB port works (Monte Single). (Groups.io archive)

## S. From the Groups.io archive, Feb 2025 (page 45)

- [ ] Room-demo audio: the glasses' speakers will not be heard by a room of people — plan how the audio reaches the room (phone speaker, or a microphone on the temple into a recorder/speaker). At a workshop the voice the audience heard was coming through the presenter's phone, not the glasses; Ray-Ban tech support says making the glasses audible to a room cannot be done (Kitty Hevener, janet gross, SmartGlasses, 24–25 Feb 2025). See use 387 for Carrie on Accessibility's lavalier-microphone method. (Groups.io archive)  — workaround from Angelo Sonnesso, SmartGlasses, 24 Feb 2025: 'You put a microphone under one of the ear pieces, and it picks up the audio just fine. I have done several demos that way.' Scott: the microphones are generically 'binaural' — they attach to your ears and thus are close to the speakers of the Ray-Bans. Decide first: are you recording the demo, or using live sound (PA system)? (Angelo). (Groups.io archive)
- [ ] Know the Meta View Settings menu: Your Glasses (General, Gestures, Notification LED Brightness, Wear Detection), Glasses Privacy, Meta AI, Audio (Auto Pause and Adaptive Volume only), Camera, Communication, Accessibility, Connected Apps, Gallery, Wi-Fi, Notifications, Help and Support, Data and Privacy, App Info, Legal and Safety, Account; bottom tabs Home, Gallery, Meta AI, Settings, left to right (Sieghard Weitzel, SmartGlasses, 26 Feb 2025). Voice changing is under Settings > Meta AI > Hey Meta Preferences (Sieghard — 'pretty sure', unverified). (Groups.io archive)
