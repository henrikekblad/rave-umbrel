# Rave for umbrelOS

A community app store for [umbrelOS](https://umbrel.com/umbrelos) with one app:
[Rave](https://github.com/henrikekblad/rave), a self-hosted webmail that collects the mail of
your Gmail, Outlook.com and other accounts into a mailbox of your own. The app brings Rave,
Dovecot (the mailbox store) and Apache Tika (attachment search). It needs umbrelOS 2.0 or later
and about 2 GB of free memory.

## Adding the store

1. In umbrelOS, open the **App Store**, then the **⋯** menu at the top right →
   *Community App Stores*.
2. Paste `https://github.com/henrikekblad/rave-umbrel` and press *Add*, then *Open* next to it.
3. Open **Rave** and press *Install*.

When you open Rave, umbrelOS shows its default credentials: the username `admin` and a
password. Sign in to Rave with them, then choose your own password in Rave under Settings → My
account → Security. umbrelOS keeps showing the initial password afterwards; it no longer works
once you have changed it.

## More

- The umbrelOS guide: [rave.sensnology.se/docs/umbrel](https://rave.sensnology.se/docs/umbrel)
  (also in the Rave repository, [docs/umbrel.md](https://github.com/henrikekblad/rave/blob/main/docs/umbrel.md))
- All of Rave's documentation: [rave.sensnology.se/docs](https://rave.sensnology.se/docs/)
- Issues: [github.com/henrikekblad/rave/issues](https://github.com/henrikekblad/rave/issues)

This repository is generated from
[deploy/umbrel](https://github.com/henrikekblad/rave/tree/main/deploy/umbrel) in the Rave
repository by `deploy/umbrel/community-store.sh`; change the app there, not here.
