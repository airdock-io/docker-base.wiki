We could waiting a little (or lot), and launch all our process as root in our docker container.
Even if the root container user is not a real root user, we think we should do something about this.
We recommend you to have a little reading time about [Docker Security Best Practice](http://linux-audit.com/docker-security-best-practices-for-your-vessel-and-containers/).

Your here ? great.

So, when you create a user into a container, this user is not known for host machine.
At this moment, if you mount a volume into this container, you could have some permission denied.
A quick and ugly solution is to set r/w permission to 'other' on host volume.


So, what we want to obtain ?

1. launch process in container with another account than 'root' (gosu utility help a lot to manage uid, and signal stories)
2. map local user in container with another thing that a random user on host. Specially when we use volume docker capability.

To obtain this, we can do:

- for each user created in a container, we can set a dedicated uid
- for each group created in a container, we can set a dedicated gid
- on host, we can create a "docker" user with those dedicated uid/gid, and manage permissions.

It is simply a statical mapping of user between container and host. The draw back of this, it's that we have something to do on host.

For example, in debian jessy we have by default this list of user (at the time of writing those lines)

```
  root:x:0:0:root:/root:/bin/bash
  daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
  bin:x:2:2:bin:/bin:/usr/sbin/nologin
  sys:x:3:3:sys:/dev:/usr/sbin/nologin
  sync:x:4:65534:sync:/bin:/bin/sync
  games:x:5:60:games:/usr/games:/usr/sbin/nologin
  man:x:6:12:man:/var/cache/man:/usr/sbin/nologin
  lp:x:7:7:lp:/var/spool/lpd:/usr/sbin/nologin
  mail:x:8:8:mail:/var/mail:/usr/sbin/nologin
  news:x:9:9:news:/var/spool/news:/usr/sbin/nologin
  uucp:x:10:10:uucp:/var/spool/uucp:/usr/sbin/nologin
  proxy:x:13:13:proxy:/bin:/usr/sbin/nologin
  www-data:x:33:33:www-data:/var/www:/usr/sbin/nologin
  backup:x:34:34:backup:/var/backups:/usr/sbin/nologin
  list:x:38:38:Mailing List Manager:/var/list:/usr/sbin/nologin
  irc:x:39:39:ircd:/var/run/ircd:/usr/sbin/nologin
  gnats:x:41:41:Gnats Bug-Reporting System (admin):/var/lib/gnats:/usr/sbin/nologin
  nobody:x:65534:65534:nobody:/nonexistent:/usr/sbin/nologin
  systemd-timesync:x:100:103:systemd Time Synchronization,,,:/run/systemd:/bin/false
  systemd-network:x:101:104:systemd Network Management,,,:/run/systemd/netif:/bin/false
  systemd-resolve:x:102:105:systemd Resolver,,,:/run/systemd/resolve:/bin/false
  systemd-bus-proxy:x:103:106:systemd Bus Proxy,,,:/run/systemd:/bin/false
```

About UID Ranges, we known that:

- The system User IDs from 0 to 99 should be statically allocated by the system, and shall not be created by applications.
- The system User IDs from 100 to 499 should be reserved for dynamic allocation by system administrators and post install scripts using useradd.

Consult [Linux From Scratch Users List](http://www.linuxfromscratch.org/blfs/view/svn/postlfs/users.html) for more information about standard user Id,
and [Debian Help](http://www.debianhelp.co.uk/usersid.htm).


### First solution: map all container user in a single host user:group

So if we use a standard uid/gid like 42/42 (uid for [dovecot](http://www.dovecot.org/)):

In a container, we can do something like:

```
	RUN /root/create-user mylocaluser 42 mylocalgroup 42
```

And on host, we can create a dedicated user (uid 42) with specific access on folder to mount with our container.

```
  sudo groupadd my-docker-group -g 42
  sudo useradd -u 42 --home /home/my-docker-user --create-home --shell /bin/bash --no-user-group my-docker-user
  sudo usermod -g my-docker-group my-docker-user
```

It enough to manage quickly their permission.
But all container cannot have their own 'private' storage on host. A little too ugly yet.


### Solution: Use a static standardized map of user

It means that we maintains a [static table](https://github.com/airdock-io/docker-base/blob/master/CommonUserList.md) of user/group per application.
And for each image using a dedicated user, we add a little notice which explain:

- how adding specific user on host
- how set permission on a folder mounted as a volume


So for each image which create a specific user :

- We add an entry in our [Common User List](https://github.com/airdock-io/docker-base/blob/master/CommonUserList.md)
- Add a run directive in dockerfile to force correct uid/gid of container user
- Add a short notice about user creation and permission in readme.


See [Common User List](https://github.com/airdock-io/docker-base/blob/master/CommonUserList.md) for more information.
