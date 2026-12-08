---
title: "Setting up 389 Directory Server"
date: 2026-12-08
layout: single
tags:
  - LDAP
  - 389-ds
  - 389 Directory Server
---

In this post, I set up [389 Directory Server](https://www.port389.org/) for an LDAP homelab. The server hosts identities and groups, then an SSSD client uses LDAP for SSH login and access control.

## Lab setup

These are the virtual machines I am using in this lab:

|Hostname|Role|Distribution|
|---|---|---|
|`debianbtw`|Jumphost|Debian Testing (forky)|
|`ldapsrv`|389 Directory Server|RHEL 10|
|`generic`|LDAP client|RHEL 10|

The jumphost and the LDAP client need to resolve the server name used in later sections, and we achieve this with `/etc/hosts`. The environment is a lab setup so this is fine, but DNS would normally provide this mapping in a permanent environment.

```bash
echo "172.16.13.210 ldap.guerzon.net" | sudo tee -a /etc/hosts
echo "172.16.13.210 ldapsrv" | sudo tee -a /etc/hosts
echo "172.16.13.212 generic" | sudo tee -a /etc/hosts
```

## Install

Normally, 389-ds is installed either as part of [FreeIPA](https://www.freeipa.org/) or via a layered product called [Red Hat Directory Server](https://www.redhat.com/en/technologies/cloud-computing/directory-server), which requires a separate purchase.

Right now, we're installing 389-ds as a standalone tool. The package we need will be coming from EPEL. The first two commands enable the matching CodeReady Builder repository and add EPEL, which provides dependencies and `389-ds-base`.

```bash
sudo subscription-manager repos --enable codeready-builder-for-rhel-10-$(arch)-rpms
sudo dnf install https://dl.fedoraproject.org/pub/epel/epel-release-latest-10.noarch.rpm

sudo dnf install -y 389-ds-base
```

Then firewalld is opened for both plaintext LDAP and LDAP over TLS.

```bash
sudo firewall-cmd --add-service=ldap --permanent
sudo firewall-cmd --add-service=ldaps --permanent
sudo firewall-cmd --reload
```

## Commands

The setup uses three 389 DS command-line tools:

- `dsctl` manages a local instance: status, start, stop, and restart.
- `dsconf` changes server configuration and plugins, and can target remote instances.
- `dsidm` manages directory identities: users, groups, accounts, and passwords.

## Configure

We start by creating a private directory for the instance definition and generated certificates. The `instance.inf` file describes the server's listening ports, Directory Manager credentials, and LDAP suffix. `Directory Manager` is the administrative identity for the directory and its password should be changed in a real deployment.

```bash
sudo mkdir /opt/389-ds
sudo chmod 0700 /opt/389-ds

cat << EOF | sudo tee /opt/389-ds/instance.inf
[general]
config_version = 2

[slapd]
instance_name = homelab
root_dn = cn=manager
root_password = Sup3rSecureP@ssword
port = 3890
secure_port = 636
self_sign_cert = True

[backend-userroot]
sample_entries = yes
suffix = dc=guerzon,dc=net
require_index = yes
EOF

sudo dscreate from-file /opt/389-ds/instance.inf
```

`dscreate` creates the database, initial entries, service, and configuration under the instance name `homelab`. The server listens on ports 3890 and 636 until they are changed below.

![dscreate](/assets/images/389-ds/dscreate.png)

### Local administration

The LDAPI socket lets local administration authenticate without typing the Directory Manager password. The `~/.dsrc` file stores the instance URI and search base so commands (like `dsconf` and `dsidm`) know which directory to use.

```bash
cat << EOF | sudo tee /root/.dsrc
[homelab]
uri = ldapi://%%2fvar%%2frun%%2fslapd-homelab.socket
basedn = dc=guerzon,dc=net
EOF
```

Some useful commands:

```bash
sudo dsctl homelab status
systemctl status dirsrv@homelab
sudo ls -l /etc/dirsrv/slapd-homelab/

sudo dsconf homelab config replace nsslapd-port=389
sudo dsctl homelab restart

sudo dsconf homelab directory_manager password_change
```

The first two commands check the instance and systemd service. The instance configuration is under `/etc/dirsrv/slapd-homelab/`. `nsslapd-port` is the standard plaintext LDAP port, so changing it to `389` aligns with the firewalld LDAP service opened earlier. Restart the instance after this change.

The final command starts a secure password prompt for the Directory Manager account. Remember this password since we will be using the Directory Manager account again multiple times ahead.

### SSL certificate

#### Root CA

This section creates a private root CA and a certificate signed by that CA. The certificate has both `serverAuth` and `clientAuth` usage, so it can be used for server TLS and, later, mutual TLS client authentication.

Create a new root CA:

```bash
COUNTRY="PH"
LOCATION="Makati City"
ORGANIZATION="Homelab"

sudo openssl genrsa -out /opt/389-ds/rootCA.key 4096
sudo openssl req -x509 -new -nodes \
    -key /opt/389-ds/rootCA.key -sha256 \
    -days 1825 \
    -subj "/C=${COUNTRY}/L=${LOCATION}/O=${ORGANIZATION}/CN=Homelab Root CA" \
    -out /opt/389-ds/rootCA.pem
```

`openssl genrsa` creates the private key for the root certificate authority. `openssl req -x509` uses that key to create a self-signed, 5-year root certificate. `rootCA.pem` will be distributed to clients so they can validate certificates signed by this CA.

Config:

```bash
SAN="DNS:ldap.guerzon.net"
sudo mkdir /opt/389-ds/certs
cat /etc/pki/tls/openssl.cnf - <<-CONFIG | sudo tee /opt/389-ds/certs/ca-selfsign-ssl.cnf

[ san ]
subjectAltName="${SAN:-root@localhost.localdomain}"

[ cert_ext ]
keyUsage = digitalSignature, keyEncipherment
extendedKeyUsage = serverAuth, clientAuth
subjectAltName = ${SAN:-root@localhost.localdomain}
CONFIG
```

The OpenSSL config adds a subject alternative name (SAN) to the certificate. `ldap.guerzon.net` must match the name clients use in the LDAP URI; otherwise their TLS validation will fail. The certificate extensions allow the key to identify the LDAP server and authenticate a TLS client.

#### Server certificate

Next, we need to generate the server key and certificate:

```bash
# generate key
sudo openssl genrsa -out /opt/389-ds/certs/ssl.key 4096

# generate csr
sudo openssl req \
    -sha256 \
    -new \
    -key /opt/389-ds/certs/ssl.key \
    -extensions cert_ext \
    -subj "/C=${COUNTRY}/L=${LOCATION}/O=${ORGANIZATION}/CN=ldap.guerzon.net" \
    -config /opt/389-ds/certs/ca-selfsign-ssl.cnf \
    -out /opt/389-ds/certs/ssl.csr

# sign the cert (server and client certificate for mTLS)
sudo openssl x509 -req -in /opt/389-ds/certs/ssl.csr \
    -CA /opt/389-ds/rootCA.pem -CAkey /opt/389-ds/rootCA.key \
    -CAcreateserial \
    -days 2048 -sha256 -extensions cert_ext \
    -extfile /opt/389-ds/certs/ca-selfsign-ssl.cnf \
    -out /opt/389-ds/certs/ssl.crt
```

`ssl.key` is the server private key. The CSR carries the server name and requested extensions, while `openssl x509 -req` signs it with the lab's root CA.

Let's also confirm that the subject, issuer, SAN, and extended key usage are correct:

```bash
sudo openssl x509 -text -noout \
    -in /opt/389-ds/certs/ssl.crt \
    | egrep -A1 -i "subject|issuer|extended key usage"
```

![cert](/assets/images/389-ds/image-1.png)

Since we now now have a certificate, we're ready to replace the default certificate.

Start by inspecting how the default certificate look like and what the nicknames are.

```bash
# get the names and attributes of the default cert:
sudo certutil -L -d /etc/dirsrv/slapd-homelab/ -f /etc/dirsrv/slapd-homelab/pwdfile.txt
# we see the nicknames of the certificates and that the CA is used for trust verification (SSL trust attribute is CT)

# delete the default entries:
sudo certutil -D -d /etc/dirsrv/slapd-homelab/ -n Server-Cert -f /etc/dirsrv/slapd-homelab/pwdfile.txt
sudo certutil -D -d /etc/dirsrv/slapd-homelab/ -n Self-Signed-CA -f /etc/dirsrv/slapd-homelab/pwdfile.txt

# add the root CA and the new ssl certificate
# this also marks the root CA as trusted
sudo certutil -A -d /etc/dirsrv/slapd-homelab/ -n "Self-Signed-CA" -t "CT,," -i /opt/389-ds/rootCA.pem -f /etc/dirsrv/slapd-homelab/pwdfile.txt
sudo certutil -A -d /etc/dirsrv/slapd-homelab/ -n "Server-Cert" -t ",," -i /opt/389-ds/certs/ssl.crt -f /etc/dirsrv/slapd-homelab/pwdfile.txt

# convert from x509 to pkcs12:
sudo openssl pkcs12 -export \
    -out /opt/389-ds/certs/ssl.pfx \
    -inkey /opt/389-ds/certs/ssl.key \
    -in /opt/389-ds/certs/ssl.crt \
    -certfile /opt/389-ds/rootCA.pem
# enter twice for empty password

# add to the ssl database:
sudo pk12util -d /etc/dirsrv/slapd-homelab/ \
    -k /etc/dirsrv/slapd-homelab/pwdfile.txt \
    -i /opt/389-ds/certs/ssl.pfx
# enter once to specify an empty password for the PFX file

sudo dsctl homelab restart
```

The PKCS#12 step bundles the server certificate, key, and root CA. `pk12util` imports that bundle into the instance's NSS database, then a restart makes 389 DS load it.

Use `openssl s_client` to verify the certificate from the network:

```bash
echo | sudo openssl s_client -CAfile /opt/389-ds/rootCA.pem -connect ldap.guerzon.net:389 -starttls ldap
```

This starts an LDAP StartTLS connection on port 389. `-CAfile` supplies the local CA chain, so a successful result should show verification against `rootCA.pem` and no hostname or trust errors.

![openssl1](/assets/images/389-ds/image-2.png)
![openssl2](/assets/images/389-ds/image-3.png)

## Administration

### Cockpit UI

The EPEL repository in the `@389ds/389-directory-server` COPR project provides the optional Cockpit module. However, as of writing, the EPEL 10 repository does not exist, so we are installing EPEL 9. Needless to say, this is not something to do in a production environment.

Cockpit itself supplies the web interface, and `cockpit-389-ds` adds directory-server management.

```bash
sudo dnf copr enable -y @389ds/389-directory-server epel-9-x86_64

sudo dnf install -y cockpit cockpit-389-ds
sudo systemctl enable --now cockpit.socket
```

The socket unit starts Cockpit on demand. Its default HTTPS listener is port 9090.

Login to Cockpit then navigate to Tools > 389 Directory Server, and we are greeted by the 389 Directory Server Console:

![cockpit](/assets/images/389-ds/image-15.png)

### Cleanups

Use `dsctl` to stop and remove the complete instance. `dsconf backend delete` removes only a named suffix and database; it is useful if an extra backend was added during testing.

```bash
sudo dsctl homelab stop
sudo dsctl homelab remove

sudo dsconf homelab backend delete testing --do-it
```

## LDAP clients

### Management from jumphost

LDAP clients, such as the Debian jumphost, need to install the OpenLDAP tools and trust the lab CA before they can use TLS. Debian stores local CA certificates in `/usr/local/share/ca-certificates/`; `update-ca-certificates` then adds them to the system trust store.

```bash
ssh ldapsrv "sudo cat /opt/389-ds/rootCA.pem" | tee /tmp/rootCA.pem

sudo apt update
sudo apt install -y ldap-utils ca-certificates openssl

sudo install -m 0644 /tmp/rootCA.pem /usr/local/share/ca-certificates/homelab-rootCA.crt
sudo update-ca-certificates
```

When running LDAP commands on the Debian jumphost, configure `~/.ldaprc` so we don't have to keep entering the same information such as the LDAP URI, search base, system CA bundle, and certificate verification behavior. `TLS_REQCERT demand` requires a valid CA chain and a server name matching the certificate.

```bash
cat << EOF > ~/.ldaprc
URI ldaps://ldap.guerzon.net
BASE dc=guerzon,dc=net
TLS_REQCERT demand
EOF
```

Test the setup by querying the demo user created with the installation:

```bash
ldapsearch -x -D "cn=manager" -W "(uid=demo_user)"
```

`-x` selects simple bind, `-D` specifies the Directory Manager, and `-W` prompts for the bind password. The filter `(uid=demo_user)` searches for the demo account under the base, which we previously configured in `~/.ldaprc`.

![ldapsearch](/assets/images/389-ds/image-4.png)

### Read-only service account

Rather than using our Directory Manager credentials, we create a service account to be used for SSSD. This account will be granted with very limited read-only access. The account is a user entry, while a separate ACI below grants it search and read permissions.

In the 389-ds server:

```bash
sudo dsidm homelab user create \
    --cn binduser \
    --uid binduser \
    --uidNumber 1001 \
    --gidNumber 1001 \
    --homeDirectory /sbin/nologin \
    --displayName binduser
sudo dsidm homelab user get binduser
sudo dsidm homelab account reset_password \
    uid=binduser,ou=people,dc=guerzon,dc=net
```

The `user create` command creates the POSIX-style account and stores it below `ou=people`. `user get` verifies the entry, and `reset_password` sets the password used by SSSD later.

We can also apply the read permission remotely. Run the following LDIF update from the jumphost:

```bash
cat << EOF > /tmp/binduser.ldif
dn: ou=people,dc=guerzon,dc=net
changetype: modify
add: aci
aci: (targetattr="*") (version 3.0; acl "Allow uid=binduser reading to everything";
 allow (search, read) userdn = "ldap:///uid=binduser,ou=people,dc=guerzon,dc=net";)
EOF

ldapmodify -D "cn=manager" -x -W -f /tmp/binduser.ldif
```

This LDIF modifies `ou=people` and adds an access control instruction (ACI). The target is all attributes (`targetattr="*"`), and the rule allows only `search` and `read` for an entry whose DN is `uid=binduser,ou=people,dc=guerzon,dc=net`.

`ldapmodify` applies it over the client configuration using Directory Manager credentials. When running on a production directory, make sure to scope this permission rather than granting it to a top-level suffix unintentionally.

## User administration

Next, I will show some ways to manage users. Of course there are more robust tools out there for user management, but for a local lab environment, this approach should be more than sufficient.

Add the following test users in the LDAP server:

- Users: `alicia` and `roberto`
- Group: `empresarios`, of which `alicia` is a member

Later, we will allow logins to the `generic` machine only for users who belong to the `empresarios` group.

```bash
# Create a new group for all employees
sudo dsidm homelab posixgroup create \
    --cn empleados \
    --gidNumber 1001

# Create new users
sudo dsidm homelab user create \
    --uid alicia --cn alicia --displayName Alicia \
    --uidNumber 1002 --gidNumber 1001 \
    --homeDirectory /home/alicia
sudo dsidm homelab user create \
    --uid roberto --cn roberto --displayName Roberto \
    --uidNumber 1003 --gidNumber 1001 \
    --homeDirectory /home/roberto
```

This is enough for UNIX purposes, but for completeness in LDAP we also add them to the LDAP group `empleados`.

```bash
sudo dsidm homelab group add_member empleados \
    uid=alicia,ou=people,dc=guerzon,dc=net
sudo dsidm homelab group add_member empleados \
    uid=roberto,ou=people,dc=guerzon,dc=net

# verify that the 2 employees have been added to the group
sudo dsidm homelab group members empleados
```

Next, we change password for both users, then add Alicia (but not Roberto) to a new group `empresarios`:

```bash
sudo dsidm homelab account reset_password \
    uid=alicia,ou=people,dc=guerzon,dc=net
sudo dsidm homelab account reset_password \
    uid=roberto,ou=people,dc=guerzon,dc=net

# Create empresarios group
sudo dsidm homelab posixgroup create \
    --cn empresarios \
    --gidNumber 2001

# Add alicia to empresarios
sudo dsidm homelab group add_member empresarios \
    uid=alicia,ou=people,dc=guerzon,dc=net
sudo dsidm homelab group members empresarios
```

`dsiadm` tool shows that Alicia is a member of the `empresarios` group:

![members](/assets/images/389-ds/empresarios-members.png)

The `uidNumber`, `gidNumber`, and `homeDirectory` fields make these entries usable as POSIX accounts. The password command sets a password interactively, `group create` creates the authorization group, and `add_member` adds Alicia to it.

Take a look at LDAP browser:

![ldap browser](/assets/images/389-ds/image-16.png)

Try to login from the jumphost:

```bash
ldapwhoami -D "uid=alicia,ou=people,dc=guerzon,dc=net" -W -x
```

`ldapwhoami` confirms that the server accepts Alicia's password and reports the authenticated DN. Of course, this checks authentication but not a particular authorization rule.

![alicia from jumphost](/assets/images/389-ds/image-5.png)

Let's also check Alicia's membership:

```bash
ldapsearch -x -D "cn=manager" -W "(uid=alicia)" memberOf
```

![alicia-before](/assets/images/389-ds/alicia-memberOf-before.png)

As we can see, even though we added Alicia to the group `empresarios`, `ldapsearch` doesn't show the group membership. We fix this in the next section.

## Plugins

The `memberOf` plugin maintains a user's `memberOf` attribute when group membership changes. This makes applications and SSSD able to evaluate group membership directly instead of searching every group.

```bash
# check status of memberOf:
sudo dsconf homelab plugin memberof status
# by default, this shows: Plugin 'MemberOf Plugin' is disabled

# enable the plugin
sudo dsconf homelab plugin memberof enable
sudo dsctl homelab restart

# configure the plugin to search for all entries below `dc=guerzon,dc=net`
sudo dsconf homelab plugin memberof \
    set --scope dc=guerzon,dc=net

# one-off task to mark alicia and roberto as a memberOf targets (only needed since they were created prior to enabling memberOf)
sudo dsidm homelab user modify alicia add:objectclass:nsmemberOf
sudo dsidm homelab user modify roberto add:objectclass:nsmemberOf

# run fixup, which will regenerate memberOf for everyone in the directory
sudo dsconf homelab plugin memberof fixup dc=guerzon,dc=net
sudo dsconf homelab plugin memberof fixup-status
```

Now, let's check Alicia's membership again from the jumphost:

![alicia membership](/assets/images/389-ds/image-6.png)

Now, we can see the group membership, not only on the default `empleados` group, but also to `empresarios`.

Let's also check Roberto's membership:

![roberto membership](/assets/images/389-ds/roberto-membership.png)

As expected, he's a member of the `empleados` group but not of `empresarios`.

### Useful commands for idm

These commands remove a user from a group or delete the user entry entirely.

```bash
sudo dsidm homelab group remove_member \
    empresarios uid=roberto,ou=people,dc=guerzon,dc=net
sudo dsidm homelab user delete \
    uid=roberto,ou=people,dc=guerzon,dc=net
```

## LDAP client machine

Here, we configure another RHEL 10 machine called `generic` to allow users to login to it using their LDAP credentials via SSH, instead of local OS accounts. The most common tool for this is `sssd`.

### SSSD configuration

First, we need to generate an SSSD config in the LDAP server using `dsidm`'s `client_config` subcommand, which I personally find very handy since we don't have to craete one from scratch.

```bash
sudo dsidm homelab client_config sssd.conf empresarios \
    | tee /tmp/sssd.conf
```

This builds a client template with POSIX and LDAP settings. We also want to allow login only for members of the `empresarios` group.

Inspect the config. Make modifications as necessary:

```bash
grep ldap_access_filter /tmp/sssd.conf

# replace the LDAP URI from the default local socket to the URI of our LDAP server:
sed -i '/^ldap_uri/c\ldap_uri = ldaps:\/\/ldap.guerzon.net' /tmp/sssd.conf
chmod o+r /tmp/sssd.conf
```

In the jumphost, we then copy the root CA's certificate and the SSSD configuration file.

```bash
# copy the root ca cert
scp /tmp/rootCA.pem generic:/tmp

ssh ldapsrv "cat /tmp/sssd.conf" | tee /tmp/sssd.conf
scp /tmp/sssd.conf generic:/tmp/
```

### Install the LDAP client

Login to `generic` and configure the LDAP dependency. Since `generic` is a RHEL server, the steps below are quite different to that of Debian.

```bash
# install ldap tools
sudo dnf install -y openldap-clients openssl-perl

# copy the root cert
sudo cp /tmp/rootCA.pem /etc/openldap/certs/

# hash it for openldap
sudo /usr/bin/c_rehash /etc/openldap/certs/
```

Install SSSD, copy the generated configuration from the previous section, and restrict it to root so the bind password is not readable by normal users.

```bash
sudo dnf install -y sssd
sudo cp /tmp/sssd.conf /etc/sssd/
sudo chmod 0600 /etc/sssd/sssd.conf
```

Use NSS lookups to confirm that the users `alicia` and `roberto` and the group `empresarios` are not yet visible to `generic`.

```bash
getent passwd alicia || echo "non-existent"
getent passwd roberto || echo "non-existent"
getent group empresarios || echo "non-existent"
```

![getent before](/assets/images/389-ds/getent-before.png)

Now, we have to configure authentication using PAM.

PAM is the authentication framework used by SSH. `authselect` enables the SSSD profile, and `oddjob-mkhomedir` creates a user's home directory at first successful login.

```bash
sudo dnf install -y authselect oddjob-mkhomedir
sudo systemctl enable --now oddjobd
sudo authselect select sssd with-mkhomedir
```

Then restart SSSD and confirm that the client now sees the LDAP accounts using the same `getent` commands before:

```bash
sudo systemctl restart sssd
```

![getent after](/assets/images/389-ds/getent-after.png)

This means those users are now known to this client with the help of SSSD. With this next command, we can also see that the users are not local OS users:

![passwd](/assets/images/389-ds/image-17.png)

As a side note, SSSD caches and exposes LDAP identities through the system name-service interface, so tools such as `getent`, SSH, and PAM can resolve them without direct LDAP calls.

### Test

Finally, we can test logging in to our LDAP client `generic` with an account located in the `ldapsrv` 389-DS server instead of a local OS account.

SSHD forwards authentication and account decisions through PAM. Alicia should succeed because SSSD has confirmed that the password is valid and that her account belongs to `empresarios`.

![alicia via ssh](/assets/images/389-ds/image-10.png)

In the ldap client machine `generic`, we can see the logins in `/var/log/secure`:

![secure](/assets/images/389-ds/image-11.png)

We also see the queries happening in `/var/log/dirsrv/slapd-homelab/access` in `ldapsrv`:

![server logs](/assets/images/389-ds/image-12.png)

What if we try to login as `roberto`, who is not supposed to have access to `generic` (since he's not a member of the `empresadores` group)?

![roberto](/assets/images/389-ds/image-13.png)

The command quickly returns after entering the password. And if we look at `/var/log/secure` again:

![secure roberto](/assets/images/389-ds/image-14.png)

As we see in the error, the authentication succeeds (ssh `auth` PAM module) but is soon denied by ssh `account` PAM module.

## Conclusion

This setup installs a 389 Directory Server instance, creates a private lab CA, and replaces the default server certificate with one for `ldap.guerzon.net`. It also creates POSIX users and groups, enables the `memberOf` plugin, and configures a read-only bind account for clients.

On `generic` LDAP client, SSSD resolves identities and group membership from LDAP, while PAM and the `empresarios` access filter control SSH login. The test with Alicia and Roberto shows both parts of that flow: authentication validates a password, and account authorization determines whether the user can log in.

*Originally published 10-05-2026, reworked and republished 08-12-2026.*
