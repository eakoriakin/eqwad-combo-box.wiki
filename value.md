## Summary
The value of the component.  
The field contains a selected item. If the user types in text focuses out and no related item is found in the list, then a new object is set as a value. The object contains two fields which names are taken from `itemValueField` and `itemTextField` parameters, e.g:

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
        [value]=fabric>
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
        [value]=fabric>
    </eq-combo-box>

TypeScript:

    export class AppComponent {
        @ViewChild('fabricsComboBox') fabricsComboBox: EqwadComboBox;
        fabric = {
            id: '2',
            name: 'Polyester'
        };

        constructor() {
            setTimeout(() => {
                let value= this.fabricsComboBox.value;
            }, 1000);
        }
    }