# Clock

An animated clock that combines an analogue face with digital numbers: the hour, minute and second values are drawn repeatedly along their rotating hands, with an AM/PM indicator, and the time updates every second.

## Built with

- HTML
- CSS — the clock face, hands and rotation angles (via CSS custom properties)
- Vanilla JavaScript — reads the current time, converts it to hand angles and animates the second hand

## Files

| File | Purpose |
| --- | --- |
| `C16.html` | The clock markup: hour, minute, second and AM/PM hands. |
| `a16.css` | Styling and positioning for the clock and its hands. |
| `C16.js` | The `Clock31` class that updates the digits and hand angles every second. |

## Run it

Serve the folder locally and open `C16.html`:

```bash
python3 -m http.server
```

Then visit `http://localhost:8000/C16.html`.

## Known issue

`C16.html` currently loads `a16.js`, but the script in this repository is named `C16.js`, and some template literals in `C16.js` are missing their backticks. Both need fixing before the clock will run as intended.

## Author

Priyansh Liya — [Priyansh-0-1](https://github.com/Priyansh-0-1)
