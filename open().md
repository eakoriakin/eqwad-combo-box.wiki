## Summary
Opens the list.

## Examples
**Opens the list**:

HTML:

    <eq-combo-box #fabricsComboBox
        (onClose)="open()">
    </eq-combo-box>

TypeScript:

    export class AppComponent {
        @ViewChild('fabricsComboBox') fabricsComboBox: EqwadComboBox;

        constructor() {
            this.fabricsComboBox.open();
        }
    }
