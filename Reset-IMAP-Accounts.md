## Reset the IMAP Client's Accounts

The IMAP client works in such a way that after the first opening, you can close and reopen it without losing the accounts.

If you anyway want to _reset_ the IMAP client to start from scratch, you can clear the endpoint-configuration of the client manually. This can be done through using this command inside of your workspace:

```smalltalk
ICEndPoint basicConnectionConfigurations removeAll.
```

After opening the IMAP client again with `ICFolderDialog open` you will see and empty IMAP Overview window.