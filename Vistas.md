__[ Información sobre vistas]__

Las vistas se encuentran en la carpeta view, dentro de la carpeta del modulo, el nombre debe terminar en View.js

`module/test/view/testView.js`

    cb.define({
        xtype: 'view',
        name: 'test',
        appendTo: 'body',

        onLoad: function(){
            alert('Vista cargada');
        },

        items: [{
            xtype: 'button',
            text: 'Test button',
            click: function(){
                alert('Button clicked!');
            }
        }]
    });