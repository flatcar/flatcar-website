---
title: Custom certificate authorities
description: How to add and configure your own CAs.
weight: 30
aliases:
    - /docs/latest/setup/security/adding-certificate-authorities/
    - ../../os/adding-certificate-authorities
    - ../../clusters/securing/adding-certificate-authorities
---

Flatcar Container Linux supports custom Certificate Authorities (CAs) in addition to the default list of trusted CAs. Adding your own CA allows you to:

- Use a corporate wildcard certificate
- Use your own CA to communicate with an installation of CoreUpdate

The setup process for any of these use-cases is the same:

1. Copy the PEM-encoded certificate authority file (usually with a `.pem` file name extension) to `/etc/ssl/certs`

2. Run the `update-ca-certificates` script to update the system bundle of Certificate Authorities. All programs running on the system will now trust the added CA.

## Adding a CA at provisioning time

Writing the certificate with Ignition is not enough on its own. On first boot, `/etc/ssl/certs/ca-certificates.crt` is still a symlink to the bundle in `/usr`, so the stock `update-ca-certificates.service` is skipped and the new CA is not trusted.

The Butane config below writes the CA and adds a oneshot unit that runs `update-ca-certificates` early in boot, before any service that needs the CA:

```yaml
variant: flatcar
version: 1.0.0
storage:
  files:
    - path: /etc/ssl/certs/my-ca.pem
      mode: 0644
      contents:
        inline: |
          -----BEGIN CERTIFICATE-----
          ...
          -----END CERTIFICATE-----
systemd:
  units:
    - name: add-custom-ca.service
      enabled: true
      contents: |
        [Unit]
        Description=Add custom CAs to the system trust store
        DefaultDependencies=no
        After=systemd-tmpfiles-setup.service clean-ca-certificates.service update-ca-certificates.service
        Before=sysinit.target
        ConditionPathIsSymbolicLink=/etc/ssl/certs/ca-certificates.crt

        [Service]
        Type=oneshot
        ExecStart=/usr/sbin/update-ca-certificates

        [Install]
        WantedBy=sysinit.target
```

The unit only runs while the bundle is still the symlink, so it does its work once, on first boot. After that the bundle is a regular file and the stock `update-ca-certificates.service` keeps it up to date. The first run rehashes all bundled CAs, which can add a few seconds to the first boot.

## More information
 * [Generate Self-Signed Certificates](generate-self-signed-certificates)
 * [etcd Security Model](https://etcd.io/docs/v3.4.0/op-guide/security/)
