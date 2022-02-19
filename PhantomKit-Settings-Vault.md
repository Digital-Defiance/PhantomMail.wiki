Welcome to the PhantomMail wiki!

![image](https://user-images.githubusercontent.com/3766240/154818338-ec83e1a5-b4f2-467d-8962-e058129ac2c5.png)

The JSON settings vault is encrypted entry by entry- all with the same password at the moment, but the capability exists to have different passwords on different setting keys.

Example settings file (password 1234)
```
{
  "enc": {
    "FileVersion": {
      "c": 463215423,
      "e": "EAAAAB\u002BLCAAAAAAAAgoKlu9u38ly7uWkDb0R85TvxQEAAAD//wMAaACOthAAAAA=",
      "i": "quo71jl3khm4tCXkZB1D1Q==",
      "n": "FileVersion",
      "s": "4VX5kpZIfAlWVS0zGcxlzw==",
      "l": 4,
      "t": "7QAAAB\u002BLCAAAAAAAAgq0jEEKwjAUBa\u002BSA4SgC01ddGMREV0UKm5KwSS\u002BRTBN4OdHyO2t6BVkVg/mzVAzY1ZdCgGOfYpZHRFB3qnTIZYZZGzAfT2Ow9fcV4YUv9GTfxnGcidcvJXiBspLpN2q1QcpuhK4ENqIwmSCFH2xwbsz6jU9EVvt4JrNQ1sYrXcNpumP8TcAAAD//wMARpcnNu0AAAA="
    },
    "MailAccounts": {
      "c": 2239383312,
      "e": "EAAAAB\u002BLCAAAAAAAAgq6Y6VomqMvfnHL\u002BZCvS/PawgAAAAD//wMAyVWVaBAAAAA=",
      "i": "n9MCm\u002BU1ifTUEKkJV\u002BhwKg==",
      "n": "MailAccounts",
      "s": "wEgibZQ1K6P8hfn\u002Bw9I6Tg==",
      "l": 0,
      "t": "8AAAAB\u002BLCAAAAAAAAgqMjsEKgkAURX/FD5AhF6UtXIREhAmC0UaExvFCQ883Mb4J/PuMFm7jbA\u002BH08yTYFSFI4IR63hSJzC8Nep85DDC655wT9q2fmgWN5ZWVOUG0KSObPz8EgyVtnQwxgWWOFq9OLrBT0szT9TmSxwVgSR45IwgXtNih56sKTFf3ROccyDqujhqflu1t28tWPY8LrZfg7t/g6mBybZD2kOn6T7DBwAA//8DAOl2dYvwAAAA"
    }
  },
  "settings": {
    "DotColor": "grey",
    "SuccessColor": "green",
    "ProgressStringColor": "white",
    "ErrorColor": "red"
  }
}
```

The latter portion of the file is the fully plaintext Settings, under the key "settings" at the tail end.
These JSON files are fully hand-editable, but are saved in minimized form for space. Feel free to save pretty printed.