# TODO
* Create separate project for the component. Do not build files. It is assumed that component files will be build in customer's project.
* Upload the component to npm.
* Create test project.
* Install the component in test project.
* See if the component works in test project.
* Add private access modifier to every private members of the component, e.g.:

    private _highlight(color: string) {
        this._el.style.backgroundColor = color;
    }
