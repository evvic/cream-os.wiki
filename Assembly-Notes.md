# Write a char to the screen
```asm
mov ah, 0eh   ; print char routine
mov al, 'A'   ; write 'A' to register al
int 10h       ; trigger interrupt (10h) for printing to screen
```

# Hello World
```asm
jmp main          ; jump over message label
message:
  db 'Hello World!', 0 ; db = databytes

print:
  mov ah, oeh     ; BIOS print char routine
._loop:
  lodsb           ; load the first char from message (looks at si register and incrmements)
  cmp al, 0
  je .done
  jmp ._loop
.done:
  ret

main:
  mov si, message ; move the address of the message to si register
  call print

ret
```
- Run `jmp` to jump over the `message` label
  - We do not want the processor to try and run the `message` label
- `db`: allows us to specify a number of characters to be loaded into memory at a certain place