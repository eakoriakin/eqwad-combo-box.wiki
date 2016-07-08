## Summary
Fires when the list is closed by the user.

## Examples
**Subscribes to `onClose` event**:

HTML:

    <eq-combo-box #fabricsComboBox
        (onClose)="close()">
    </eq-combo-box>

TypeScript:

    export class AppComponent {
        @ViewChild('fabricsComboBox') fabricsComboBox: EqwadComboBox;

        close() {
            // Handle the event.
        }
    }