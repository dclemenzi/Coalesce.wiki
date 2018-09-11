## Install JQuery

    npm install jquery
    import $ from 'jquery'

## bootstrap 

https://www.npmjs.com/package/react-bootstrap

## collapse

https://www.npmjs.com/package/react-collapse

## toggle button

npm install react-toggle-button

## Common Comoponents
    
    npm link ../common-components

## Referencing Elements

    componentDidMount() {
        console.log(that.graph.offsetWidth)
    }

    <div ref={graph => this.graph = graph} className="ui-widget-content">
            ...
    </div>

## NPM Caching

    npm config set cache ~/.npm --global 