Welcome to the PhantomMail wiki!

![image](https://user-images.githubusercontent.com/3766240/154818338-ec83e1a5-b4f2-467d-8962-e058129ac2c5.png)

The JSON settings vault is encrypted entry by entry- all with the same password at the moment, but the capability exists to have different passwords on different setting keys.

Example settings file (password 1234)
```
{
  "enc": {
    "MailAccounts": {
      "c": 2239383312,
      "e": "EAAAAB\u002BLCAAAAAAAAgqqcw3mU2oOdP9ivfbePI19awAAAAD//wMAjHlmMRAAAAA=",
      "i": "XtDs8uEUEQNY4bsYLqjkYA==",
      "n": "MailAccounts",
      "s": "kvo8FdsdcIF5F31PJQUiZw==",
      "l": 0,
      "t": "8AAAAB\u002BLCAAAAAAAAgqMjsEKgkAURX/FD5AhF6UtXIREhAmC0UaExvFCQ883Mb4J/PuMFm7jbA\u002BH08yTYFSFI4IR63hSJzC8Nep85DDC655wT9q2fmgWN5ZWVOUG0KSObPz8EgyVtnQwxgWWOFq9OLrBT0szT9TmSxwVgSR45IwgXtNih56sKTFf3ROccyDqujhqflu1t28tWPY8LrZfg7t/g6mBybZD2kOn6T7DBwAA//8DAOl2dYvwAAAA"
    },
    "FileVersion": {
      "c": 463215423,
      "e": "EAAAAB\u002BLCAAAAAAAAgq62bwozSwurnWdiPHr849r1AEAAAD//wMAZueE8xAAAAA=",
      "i": "KPIjPpS9M9wUhuMd3YOcuw==",
      "n": "FileVersion",
      "s": "kvo8FdsdcIF5F31PJQUiZw==",
      "l": 4,
      "t": "7QAAAB\u002BLCAAAAAAAAgq0jEEKwjAUBa\u002BSA4SgC01ddGMREV0UKm5KwSS\u002BRTBN4OdHyO2t6BVkVg/mzVAzY1ZdCgGOfYpZHRFB3qnTIZYZZGzAfT2Ow9fcV4YUv9GTfxnGcidcvJXiBspLpN2q1QcpuhK4ENqIwmSCFH2xwbsz6jU9EVvt4JrNQ1sYrXcNpumP8TcAAAD//wMARpcnNu0AAAA="
    }
  },
  "settings": {
    "ErrorColor": "red",
    "DotColor": "grey",
    "ProgressStringColor": "white",
    "SuccessColor": "green"
  }
}
```

The latter portion of the file is the fully plaintext Settings, under the key "settings" at the tail end.
These JSON files are fully hand-editable, but are saved in minimized form for space. Feel free to save pretty printed.