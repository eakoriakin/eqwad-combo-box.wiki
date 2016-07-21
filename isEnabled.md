## Summary
Determines whether the component is enabled.

## Default value
Value: `true`

## Returns
Type: `Boolean`

## Examples
**Sets `isEnabled` field**:

HTML:

    <eq-combo-box #fabricsComboBox
        [isEnabled]="false">
    </eq-combo-box>

TypeScript:

    export class AppComponent {
        @ViewChild('fabricsComboBox') fabricsComboBox: EqwadComboBox;
    }

**Gets `itemValueField` field**:

HTML:

    <eq-combo-box #fabricsComboBox
        [isEnabled]="false">
    </eq-combo-box>

TypeScript:

    export class AppComponent {
        @ViewChild('fabricsComboBox') fabricsComboBox: EqwadComboBox;

        constructor() {
            setTimeout(() => {
                let isEnabled = this.fabricsComboBox.isEnabled;
            }, 1000);
        }
    }