# Temporary Files (tmp)

Temporary files were created in the **/tmp** directory

* Without Management, these files could stay around for a long time
* As a solution, the /tmp directory could be created on a RAM drive

Now, **systemd-tmpfiles** is started while booting and manages temporary files and directories.

* This will create and delete **tmp** files automatically, according to the configuration files in the following locations:&#x20;

```
- /usr/lib/tmpfiles.d (rpm packages provided management)
- /etc/tmpfiles.d (Configs that you created)
- /run/tmpfiles.d (system-generated configs)
```

systemd-tmpfiles works with related services to manage temp files

* **systemd-tmpfiles** works with related services to manage tmp files
* **systemd-tmpfiles-setup.service** creates and removes tmp files according to the configs.&#x20;
* **systemd-tmpfiles-clean.timer** calls the **systemd-tmpfiles-clean.service** to remove tmp files
  * Default configs:&#x20;
    * This happens 15 mins after reboot
    * Happens daily

***

### Managing tmp files&#x20;

In the configuration files, specify what to do with the tmp files.&#x20;

* You can specify what to do with tmp files:&#x20;

```
d /run/myfiles 0750 root root
```

This will create the directory specified above if necessary. No action if it already exists.&#x20;

```
D /run/myfiles 0750 root root 1d 
```

This will create the directory if necessary, and wipe its contents if it already exists. Files older than 1 day are eligible for automatic removal.&#x20;

{% hint style="info" %}
man tmpfiles.d provides detailed information and exmaples
{% endhint %}
