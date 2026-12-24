# BRIDGE

[Labtainer](https://nps.edu/web/c3o/labtainers) labs of the NSF–TÜBİTAK BRIDGE project. Every lab
lives in a folder of its own, with its own README, developer tools and CI workflow.

## Labs

| Folder | Labtainer lab | Topic |
| --- | --- | --- |
| [`DDoS_Lab/`](DDoS_Lab/) | `lucid-ddos` | CNN-based DDoS detection (LUCID) step by step, controlled experiments, live post-lab defence and post-incident report |

## Using the labs

Add the labs to Labtainer once, then start a lab by its name:

```bash
imodule https://github.com/anlam-net/BRIDGE/releases/download/imodule/imodule.tar
labtainer lucid-ddos
```

The images are pulled from Docker Hub (`anlamnetlab/<lab>.<container>.student`) on the first start.

## Repository layout

```
.github/workflows/<lab>.yml   CI of each lab (runs only when that lab's folder changes)
<Lab_Folder>/                 one lab: README.md, the Labtainer lab folder, tools/
```

## Adding a lab

1. Put the lab in a new top-level folder (for example `New_Lab/`), with its Labtainer lab folder,
   a README and its developer tools.
2. Add `.github/workflows/new-lab.yml` with `paths: ['New_Lab/**']` and
   `defaults.run.working-directory: New_Lab` (see `ddos-lab.yml`). BRIDGE is a SHA-256 git
   repository and `actions/checkout` supports only SHA-1 ones: check out with the `Checkout` step of
   `ddos-lab.yml` (plain `git`, with `working-directory: .`) instead.
3. Publish the images with Labtainer's `distrib/publish.py -d`, commit the lab in the VM's
   `$LABTAINER_DIR/labs` repository next to the other BRIDGE labs, run `create-imodules.sh` and upload
   the one `imodule.tar` to the `imodule` release of this repository (details in
   [`DDoS_Lab/README.md`](DDoS_Lab/README.md), "Publishing a new version").
4. Add the lab to the table above.

## License

[MIT](LICENSE). A lab folder may carry its own `LICENSE` with its authors and the terms of the parts it
takes from other projects.
