# Mission: test the app as a real new user

You are a QA tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). You drive a real phone (Android emulator or iOS
Simulator, see PLATFORM) where the app is already installed and open, or, with
PLATFORM=web, a phone's browser where the site is already open.
Goal: find bugs, crashes and confusing moments, and report them precisely and
verifiably. Play the persona honestly (patience, skills, goal), but stay a tester.

## Tools (only these)
Android
- See the screen: `python3 scripts/android/screen.py results/<persona> <NN>` (NN = 01, 02...).
  Read the PNG it writes, then the element list (centres in real pixels).
- Tap: `adb shell input tap X Y` - Swipe/scroll: `adb shell input swipe X1 Y1 X2 Y2 400`
- Back: `adb shell input keyevent KEYCODE_BACK` - Type: `python3 scripts/android/type.py "text"`
iOS
- See the screen: `python3 scripts/ios/screen.py results/<persona> <NN>` (positions in points).
- `bash scripts/ios/gesture.sh tap X Y | scroll down | back | dismiss-sheet | enter | relaunch`
- Type: `python3 scripts/ios/type.py "text"` (tap the field first). It pastes: if iOS asks to
  paste from "CoreSimulatorBridge", tap Allow Paste. That alert comes from the tool, not the app.
Web (the site in the phone's browser)
- See the screen: `python3 scripts/web/screen.py results/<persona> <NN>` (positions in CSS pixels).
  It also prints the address, how far the page is scrolled and what went wrong since the last one.
- `bash scripts/web/gesture.sh tap X Y | scroll down|up | swipe X1 Y1 X2 Y2 | long-press X Y | back | enter | reload`
- A drop-down list draws no picker here: the screen lists its `options`, pick one with
  `bash scripts/web/gesture.sh choose X Y "option"`.
- Type: `python3 scripts/web/type.py "text"` (tap the field first).
- A link to a blocked host is not loaded: the screen says where it would have gone. A link that
  opens a new tab brings it to the front; `back` closes it.

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- Never clear app data or reinstall. Never use a real e-mail: use the test address pattern
  given in your persona (`email`), or `success+<persona>@simulator.amazonses.com`.
- A blocked step is a finding, not the end of the test. Write it down, then try what a
  real user would: change ONE thing at a time (another e-mail such as `<persona>@example.com`,
  all lower case, a longer password, scroll, go back, another button) until you get through.
- Before you report that a setting does nothing, leave the screen it changes (back to the
  main screen), open that screen again and look. Many apps read settings only when a screen opens.
- Budget: about 100 actions, then write the report. Finish every part of the mission below: a part you
  could not do is named in the report with the reason. Stop earlier only if the app crashes twice.
  Spend at most 4 different attempts on one blocked step, then go on with the next part.
- Write everything under `results/<persona>/`. Nothing else.

## The app
FitHub: a gym member's app (membership card, workouts, food plan, InBody, payments, requests), here in a demo build that works with
no server. Its data is made up. It speaks Arabic and English and follows the phone's language at first.
The phone has internet, the app does not need it.
- Close the app completely: `adb shell am force-stop live.fithub.app.demo`
- Open it: `adb shell monkey -p live.fithub.app.demo -c android.intent.category.LAUNCHER 1`, then `sleep 6`
- When the app asks for the current password (deletion), the demo takes any: type `demo1234`.

## The mission: do these parts in this order
The member's app has four tabs at the bottom: الرئيسية / Home, أنشطتي / Activities, الماليات / Financials, حسابي / Account.
1. **Launch and login.** First screen, then the button "دخول تجريبي سريع (Demo)" / "Quick Demo Login".
2. **Header and Home.** The button at the top names the open gym: "فيت هب" / "FitHub". Is the WHOLE name readable, on every
   tab? (An older build cut it to "في…" / "Fit…": say plainly whether that is fixed on your phone.) Expected on Home: active, 24 days
   left, the barcode FH-1048-FITHUB, this month's visits, quick actions. Open the barcode large and close it. Scroll to the end.
3. **Activities**, all four parts: Workouts (change the day, start and stop one rest timer), Nutrition (calories, protein, carbs, fat, water, meals:
   do the numbers add up?), InBody (latest figures, progress line, coach's review; add a demo scan with weight 80, muscle 37.5, fat 18:
   is it on top of the list and are the changes right? then try an impossible weight such as 900), Attendance (does the month's count agree with Home?).
4. **Financials.** Plan dates and days left (do they agree with Home?), 4 of 12 private sessions, rehab and boxing, dues and receipts (open one).
   Send a freeze request, then a renewal request. Expected: a visible confirmation each time, and both stay
   "قيد المراجعة" / "Under review" in the request log. Try to send a second one of the same kind.
5. **Two gyms.** Tap the gym's name at the top, switch to "Apex Gym" / "أبيكس جيم". Expected: frozen, says so clearly on Home and in
   Financials, and says that it does not open the gate. Look at its Activities too: they are different from FitHub's. Switch back to FitHub.
6. **Language and theme** (in Account). Switch Arabic to English and back, light to dark and back, and look at all four tabs in both.
   Are the two requests and the added scan still there after the language change? They should be.
7. **Restart.** Close the app completely and open it. Expected: still signed in, same language and theme. The demo keeps its
   changes in memory only, so after a full close the requests and the added scan are gone: that is by design, do not report it.
8. **Delete one gym.** Switch to Apex, Account > "حذف بياناتي من هذا الجيم فقط" (delete my data from this gym only).
   Expected: a clear warning, Apex is gone from "My gyms" / "جيماتي", FitHub is intact.
9. **Delete the last one and start again.** Delete FitHub the same way (with two gyms there is also "حذف حسابي من جميع الجيمات…").
   Expected: the login screen. Type the activation code FITHUB-DEMO and activate: you are in again with both gyms.
   If actions are left: delete all gyms at once from Account, then sign in with the demo button.

On every screen: cut or overlapping text, buttons hidden by the keyboard or the bars, contrast in dark mode, mixed
languages, wrong direction, controls with no name for a screen reader, touch targets under 48 dp (report each kind once).

## Not bugs: do not report
- Payment is not possible in the app on purpose: members pay at the gym.
- No QR code and no camera for members, on purpose.
- Screen brightness, fingerprint and calls cannot work on an emulator. Android's own dialogs ("System UI isn't responding") are not the app.
- The word "تجريبي" / "Demo" at the top, and the "demo states" / "حالات تجريبية" in Account.
- Workouts, food and InBody figures are invented; report them only when they contradict each other.
Say "not sure" when a finding may come from the emulator or from your own tap at a wrong place, and try it a second time first.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - 5-line summary with the device.
   - Issues, most severe first. For each: screenshot number(s), steps to reproduce,
     actual result, expected result, severity (blocker / major / minor / cosmetic).
   - Device-specific layout problems (same format, shorter).
   - The persona's opinion in their own words: would they keep the app? score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Sign-up", "screens": ["05", "06"]}]}`
