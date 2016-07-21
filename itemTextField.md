## Summary
The value of the component.  
The field contains selected item when a user selects an item. If the user types in text and no related item is found in the list then a new object is assigned to `value` field. The object contains only one property which has a name of `itemTextField` field. E.g. if `itemTextField` is equals to "name" then the object will be as follows:

    {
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
        [itemTextField]="'name'"
        [value]=fabric>
    </eq-combo-box>

TypeScript:

    export class AppComponent {
        @ViewChild('fabricsComboBox') fabricsComboBox: EqwadComboBox;
        fabric = { name: 'Polyester', id: '2' };
    }

**Gets `itemTextField` field**:

HTML:

    <eq-combo-box #fabricsComboBox
        [itemTextField]="'name'"
        [value]=fabric>
    </eq-combo-box>

TypeScript:

    export class AppComponent {
        @ViewChild('fabricsComboBox') fabricsComboBox: EqwadComboBox;
        fabric = { name: 'Polyester', id: '2' };

        constructor() {
            setTimeout(() => {
                let value= this.fabricsComboBox.value;
            }, 1000);
        }
    }