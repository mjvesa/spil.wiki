Requirements for Scheme implementations used in Spil
====================================================
Spil is intended to be a minimal but flexible programming environment. Those aspects create some requirements for the Scheme implementations used on both server and client side. Not every JVM or JS Scheme out there is a candidate Scheme. Here's a list of the current main requirements:

 * R4RS Scheme at minimum (maybe even maximum?)
 * Support for Common Lisp defmacro type macros
 * File size less than 1Mb, preferrably few hunded Kbs at most
 * SRFIs supported or functionality reproducable in host environment
   - 6 Basic String Ports (used for client-server communication)

Schemes currently in use
------------------------
 * Client: BiwaScheme
 * Server: JScheme

Schemes under consideration
---------------------------
 * jsScheme
 * Norvig's JScheme

Schemes considered, but rejected
--------------------------------
 * Kawa
   - Many features supported, but too large
