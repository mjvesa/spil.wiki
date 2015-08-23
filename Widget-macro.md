Widget macro
============

The widget macro can be used to create custom Vaadin components. The macro consumes a definition
that contains all parts of a custom component: client side,  server side, server to client rpc,
client to server rpc and shared state. Only the client part is mandatory. This representation is
sufficiently compact to be used inline for small components, but it can naturally
be used to create components of arbitrary complexity and size. Here is the complete form:

```
(widget
  (client
    (client-rpc (<variable> <formal>) <body>)
    (on-state-change <body>))
  (server-rpc (<variable> <formal>) <body>))
```

Description of all the parts follows.


Client
------
This part initializes the client side. The code found here is uploaded to the client and executed there
under a different Scheme interpreter. This means that the only way to communicate with the server parts is
to use RPC or shared state.

The client part may contain client-rpc or on-state-change expressions. These can be used to add a hook for
shared state changes and register client rpc functions. 

Everything under the client part is placed into it's own closure to separate widgets from each other.


client-rpc
----------
Client-rpc is used to register a client-rpc function under the given name. It has a a single parameter which
receives any values sent to the rpc as a list. The server-side counterpart is the call-client-rpc procedure.

on-state-change
---------------
The on-state-change part defines an expression that is evaluated when the shared state of the component is changed.
There should be just one on-state-change part per widget, as there is only one state object that changes. 

While the usual shared state fields are accessible using the JavaScript integration in BiwaScheme, there is also an S-expression passed in shared state that is more natural to use in plain Scheme. To get the shared state use the get-state procedure. On the server side set-widget-state sets the state.

server-rpc
----------
There can multiple server-rpc parts, each of which defines a new server-rpc function that can be called from the
client side using call-server. They have one parameter, which receives a list that has been given as argument
to the call-sever call which invoked it.


Definition of re-usable components
----------------------------------
While widgets can be created inline, it is often more reasonable to create re-usable widgets that are defined
only once and used multiple times. This could be done using normal procedures or in let-blocks, but those
widgets would not be configurable. Macrows however allow modification trough the use of quasi-quote and unquote.
Here's a simple example of a label whose value is obtained from a parameter:

```
(define-macro (basic-label text)
  `(widget
    (client
     (let ((lbl (element-new '(div ,text))))
       (append-to-root lbl)
              (js-invoke lbl "addEventListener" "click"
                  (js-closure (lambda (ev)
                                (call-server 'clicked '()))))))
    (server-rpc (clicked value)
                (display "Clicked label!"))))
