### Listing Users

See the existing users on the system.
```bash
$ ovpm user list

+---+-----------+--------------+--------------------------------+-----------+---------+
| # | USERNAME  |      IP      |           CREATED AT           | VALID CRT | PUSH GW |
+---+-----------+--------------+--------------------------------+-----------+---------+
| 1 | mustafa * | 10.9.0.2/24  | Tue Sep 26 10:22:51 +0300 2017 | true      | false   |
| 2 | acagman * | 10.9.0.3/24  | Tue Oct  3 17:03:42 +0300 2017 | true      | true    |
| 3 | user      | 10.9.0.4/24  | Tue Oct  3 17:15:20 +0300 2017 | true      | true    |
| 4 | joe       | 10.9.0.5/24  | Wed Oct  4 10:21:29 +0300 2017 | true      | true    |
+---+-----------+--------------+--------------------------------+-----------+---------+
```



### Creating Users
Users can be created via CLI or web interface.

```bash
$ ovpm create user -u <username> -p <password>

INFO[0000] user created: joe
```