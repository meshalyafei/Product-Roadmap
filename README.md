# Product Roadmap

Book roadmap website. It shows nothing until the password is entered.

Site: https://meshalyafei.github.io/Product-Roadmap/

- Books, covers and notes are saved in the private Product-Roadmap-data repo, not here.
- `key.enc.json` is the GitHub key for that repo, locked with the password.
- `sealed/` holds the map files, encrypted with AES-256-GCM: 12 bytes of IV, then the data and its 16-byte tag. Their key is `map.key` in Product-Roadmap-data. Don't delete it, because the maps can't be opened without it.
