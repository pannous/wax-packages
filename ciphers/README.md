# ciphers  

The classic hand ciphers and Morse code. Letters keep their case; spaces, digits and punctuation pass unchanged.  

```wax
use "packages/ciphers/ciphers.wax"
print caesar("Hello, World!", 3)              # Khoor, Zruog!
print vigenere("attack at dawn", "lemon")     # lxfopv ef rnhr
print to_morse("SOS")                         # ... --- ...
```

Words: `caesar`, `uncaesar`, `rot13`, `atbash`, `vigenere`, `unvigenere`, `to_morse`, `from_morse`.  
Morse code here has the letters a to z and the digits; any other character is refused.  

Try it in this folder: `wax example.wax`; its tests: `wax test_ciphers.wax`.  
