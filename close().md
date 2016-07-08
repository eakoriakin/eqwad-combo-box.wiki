## Summary
Closes the list.

## Examples
**Closes the list**:

HTML:

    <eq-combo-box #fabricsComboBox
        (onClose)="close()">
    </eq-combo-box>

TypeScript:

    export class AppComponent {
        @ViewChild('fabricsComboBox') fabricsComboBox: EqwadComboBox;

        constructor() {
            this.fabricsComboBox.close();
        }
    }
