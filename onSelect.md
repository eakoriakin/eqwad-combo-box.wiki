## Summary
Fires when an item from the list is selected by the user.

## Examples
**Subscribes to `onSelect` event**:

HTML:

    <eq-combo-box #fabricsComboBox
        (onSelect)="select($event)">
    </eq-combo-box>

TypeScript:

    export class AppComponent {
        @ViewChild('fabricsComboBox') fabricsComboBox: EqwadComboBox;

        select(item: Object) {
            // Handle the event.
        }
    }