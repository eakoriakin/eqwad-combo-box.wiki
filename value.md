## Summary
The value of the component.  
The field contains a selected item. If the user types in text, focuses out and typed item is found in the list, then a new object will be set as a value. The object contains two fields which names are taken from `itemValueField` and `itemTextField` parameters. E.g., if `itemValueField` equals to 'id' and `itemTextField` - to 'name', then the object will be as follows:

    {
        id: '',
        name: ''
    }

## Default value
Value: `null`

## Returns
Type: `Object`

## Examples
**Sets `value` field**:

HTML:

    <eq-combo-box #fabricsComboBox
        [value]="fabric">
    </eq-combo-box>

TypeScript:

    export class AppComponent {
        @ViewChild('fabricsComboBox') fabricsComboBox: EqwadComboBox;
        fabric = {
            id: '2',
            name: 'Polyester'
        };
    }

**Gets `value` field**:

HTML:

    <eq-combo-box #fabricsComboBox
        [value]="fabric">
    </eq-combo-box>

TypeScript:

    export class AppComponent {
        @ViewChild('fabricsComboBox') fabricsComboBox: EqwadComboBox;
        fabric = {
            id: '2',
            name: 'Polyester'
        };

        constructor() {
            let value = this.fabricsComboBox.value;
        }
    }