# Terminal Marquee

A simple terminal script that scrolls text across the screen like a marquee display.


## Usage

```bash
./marquee "your message here"
```

Or pipe in output from other commands:

```bash
figlet "HELLO" | ./marquee
toilet "cool" | ./marquee
```


## Features

- Scrolls text right to left at readable speed
- Waits 1 second after message leaves screen, then repeats
- Hides cursor during scroll for clean display
- Auto-detects terminal width


## Requirements

- Python 3
- Optional: figlet or toilet for ASCII text


## Speed

Default speed is 0.15 seconds per frame. To adjust, edit the last line of the script:

```python
marquee_scroll(lines, delay=0.15)  # change 0.15 to 0.1 (faster) or 0.2 (slower)
```


## Exit

Press `Ctrl+C` to stop.
