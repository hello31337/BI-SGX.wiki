To login/register to BI-SGX and designate processes to request to BI-SGX, clients have to prepare dedicated login context file named `login.ini`.

## Common part
Line 1 to Line3 of `login.ini` are common parts of `login.ini`. Both data owners and researchers must write username, password and user mode like following:

```
SampleUserName
SamplePassword1234
O
```

If you write `O` in Line 3, it means you will login/register as data owner, who can mainly use cloud storage features. On the other hand, if you write `R`, you can login as researcher, who can mainly use interpreter for secret computation.

If you login as researcher, you don't have to write additional options anymore.