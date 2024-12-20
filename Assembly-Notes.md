# Write a char to the screen
```asm
mov ah, 0eh   ; 
mov al, 'A'   ; write 'A' to register al
int 10h       ; trigger interrupt (10h) for printing to screen
```