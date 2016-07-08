## Summary
Fires when the list is opened by the user.

## Examples
**Subscribes to `onOpen` the event**:

HTML:

    <eq-combo-box #fabricsComboBox
        (onOpen)="open()">
    </eq-combo-box>

TypeScript:

    export class AppComponent {
        @ViewChild('fabricsComboBox') fabricsComboBox: EqwadComboBox;

        open() {
            // Handle the event.
        }
    }