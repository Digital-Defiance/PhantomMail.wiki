Welcome to the PhantomMail wiki!

![image](https://user-images.githubusercontent.com/3766240/154818338-ec83e1a5-b4f2-467d-8962-e058129ac2c5.png)

The JSON settings vault is encrypted entry by entry- all with the same password at the moment, but the capability exists to have different passwords on different setting keys.

Example settings file (password 1234)
```
{
  "enc": {
    "MailAccounts": {
      "c": 2239383312,
      "e": "EAAAAB\u002BLCAAAAAAAAgriySy3VTBknNwv/\u002B1IqZsGFwAAAP//AwACLYAMEAAAAA==",
      "i": "rCnym6SYQUHIrcypOktchQ==",
      "n": "MailAccounts",
      "s": "YclBcru4viRsgGCn40kAYg==",
      "l": 0,
      "t": "8AAAAB\u002BLCAAAAAAAAgqMjsEKgkAURX/FD5AhF6UtXIREhAmC0UaExvFCQ883Mb4J/PuMFm7jbA\u002BH08yTYFSFI4IR63hSJzC8Nep85DDC655wT9q2fmgWN5ZWVOUG0KSObPz8EgyVtnQwxgWWOFq9OLrBT0szT9TmSxwVgSR45IwgXtNih56sKTFf3ROccyDqujhqflu1t28tWPY8LrZfg7t/g6mBybZD2kOn6T7DBwAA//8DAOl2dYvwAAAA"
    }
  },
  "settings": {
    "ErrorColor": "red",
    "ProgressStringColor": "white",
    "SuccessColor": "green",
    "DotColor": "grey"
  }
}
```

The latter portion of the file is the fully plaintext Settings, under the key "settings" at the tail end.
These JSON files are fully hand-editable, but are saved in minimized form for space. Feel free to save pretty printed.