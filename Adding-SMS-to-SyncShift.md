## Purpose

The **Text Shift Details** button lets student employees share a shift with a coworker by text.

## Setup

1. Add a **Text Shift Details** button to the schedule screen.
2. When the employee taps the button, get the selected shift’s date and hours from the schedule database.
3. Use Android’s `ACTION_SENDTO` intent with `smsto:` to open the phone’s messaging app with a draft.
4. Let the employee choose a recipient, review the draft, and tap **Send**.

**Example draft:** Can you cover my Friday, November 27 shift from 2:00 to 6:00 p.m.?

## Testing

1. Select a shift and tap **Text Shift Details**. Check that the draft shows the correct date and hours.
2. Close the draft before sending. Check that the shift and swap status stay the same.
3. Send a test message from an SMS-capable phone and ask the recipient to confirm that it arrived.

## Reference

- [Android Developers — Common Intents](https://developer.android.com/guide/components/intents-common)