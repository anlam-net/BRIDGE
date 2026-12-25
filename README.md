# BRIDGE

[Labtainer](https://nps.edu/web/c3o/labtainers) labs of the NSF–TÜBİTAK BRIDGE project. Every lab
lives in a top-level folder of its own, with its own README, developer tools, CI workflow and
license, so the labs can be developed side by side without touching each other.

## Labs

<!-- One row per lab, in the order the labs were added. Update the row when the lab's status changes.
     Status: Planned | In development | Published (images on Docker Hub, lab in the imodule) -->

| Folder | Labtainer lab | Topic | Status | imodule |
| --- | --- | --- | --- | --- |
| [`DDoS_Lab/`](DDoS_Lab/) | `lucid-ddos` | CNN-based DDoS detection (LUCID) step by step, controlled experiments, live post-lab defence and post-incident report | Published | [`DDoS_Lab.tar`](https://github.com/anlam-net/BRIDGE/releases/download/imodule/DDoS_Lab.tar) |
| – | – | Adversarial machine learning | Planned | – |
| – | – | Blockchain | Planned | – |
| – | – | Software vulnerabilities | Planned | – |

## Using the labs

Every published lab has an imodule of its own, named after its folder (the imodule column of the
[Labs](#labs) table), and one more imodule carries all of them. In the
`labtainer-student` terminal of a Labtainer VM, add either the labs you need, one command per lab,

```bash
imodule https://github.com/anlam-net/BRIDGE/releases/download/imodule/<Name_Lab>.tar
# for example: imodule https://github.com/anlam-net/BRIDGE/releases/download/imodule/DDoS_Lab.tar
```

or every BRIDGE lab at once (labs published later then come with `imodule -u`):

```bash
imodule https://github.com/anlam-net/BRIDGE/releases/download/imodule/imodule.tar
```

Each URL is added once. Then start a lab by its Labtainer name:

```bash
labtainer <lab>            # for example: labtainer lucid-ddos
```

The images are pulled from Docker Hub (`anlamnetlab/<lab>.<container>.student`) on the first start.
The student manual of every lab is linked from its README and opens when the lab starts.

## Docker Hub images

The images of all BRIDGE labs are in the Docker Hub namespace
[`anlamnetlab`](https://hub.docker.com/u/anlamnetlab). Docker Hub has no folders, so the lab name
groups them, as the lab folders do here: Labtainer names every image
`anlamnetlab/<lab>.<container>.student` (`REGISTRY anlamnetlab` in the lab's `config/start.config`).

| Folder | Images |
| --- | --- |
| `DDoS_Lab/` | `anlamnetlab/lucid-ddos.server.student`, `.attacker1.student`, `.attacker2.student`, `.client.student` |

Give every image the short description `BRIDGE · <Folder>: <container> container of the <lab>
Labtainer lab` and link the lab's folder in its overview, so the images can be traced back to this
repository.

## Working on the labs

**Get the repository.** BRIDGE is a SHA-256 git repository: use Git 2.29 or newer (`git --version`);
`git clone` recognizes the format by itself.

```bash
git clone https://github.com/anlam-net/BRIDGE.git
cd BRIDGE
```

**Work on a branch and open a pull request.** Keep `main` working; every change goes through a pull
request so the lab's CI checks it first.

```bash
git switch main && git pull                  # start from the latest main
git switch -c name-lab/short-description     # for example: ddos-lab/fix-quiz-typo
# ... edit the files in your lab's folder ...
git add Name_Lab/
git commit -m "Name_Lab: what changed"
git push -u origin name-lab/short-description
```

Then open the pull request on GitHub (or `gh pr create`), wait until the lab's CI is green and merge
it. Before starting the next change, update your copy: `git switch main && git pull`.

**Try the lab in Labtainer.** Copy the Labtainer lab folder into `$LABTAINER_DIR/labs/` of a Labtainer
VM and build and start it there from your copy with
`cd $LABTAINER_DIR/scripts/labtainer-student && rebuild <lab>`. `DDoS_Lab/tools/push_to_vm.sh` copies
the DDoS lab over SSH and can serve as an example for the other labs.

## Repository layout

```
.github/workflows/<lab>.yml   CI of one lab; runs only when that lab's folder changes
.github/workflows/imodule.yml builds the imodules (<Name_Lab>.tar, imodule.tar) and uploads them (run by hand)
.github/imodule-labs.txt      the published labs that go into the imodules
<Lab_Folder>/                 one lab:
    README.md                     what the lab teaches, layout, developer tools, publishing
    LICENSE                       authors of the lab and terms of the parts taken from other projects
    <labtainer-lab>/              the Labtainer lab (config/, dockerfiles/, instr_config/, docs/, ...)
    tools/                        developer tools and checks run by the CI
LICENSE                       license of the repository (MIT)
```

## Adding a lab

1. **Folder.** Create a top-level folder named after the lab (`Name_Lab/`, like `DDoS_Lab/`) with the
   Labtainer lab, a `README.md`, a `LICENSE` and the developer tools. Keep everything of the lab in
   that folder; do not change other labs' folders.
2. **CI.** Copy `.github/workflows/ddos-lab.yml` to `.github/workflows/name-lab.yml` and change the
   workflow name, the `paths` filters (`Name_Lab/**` and the workflow file itself), the concurrency
   group, `defaults.run.working-directory: Name_Lab` and the jobs. Keep the `Checkout` step as it is:
   BRIDGE is a SHA-256 git repository and `actions/checkout` supports only SHA-1 repositories.
3. **Registry.** Set `REGISTRY anlamnetlab` in the lab's `config/start.config` and publish the images
   with Labtainer's `distrib/publish.py -d -l <lab>` (they become `anlamnetlab/<lab>.<container>.student`).
4. **imodule.** Once the images are on Docker Hub, add `<Name_Lab>/<lab>` to
   [`.github/imodule-labs.txt`](.github/imodule-labs.txt), merge it into `main` and run the
   [`imodule`](.github/workflows/imodule.yml) workflow (Actions > imodule > Run workflow, or
   `gh workflow run imodule.yml -R anlam-net/BRIDGE`). It builds `<Name_Lab>.tar` (named after the lab folder) for every listed lab and
   `imodule.tar` with all of them, in the layout of Labtainer's `create-imodules.sh`, and uploads them
   to the `imodule` release; it also moves the tag `imodule` to that commit (the release's source code
   archives) and rewrites the release notes. Do not rename the release or the files: they are the students' URLs.
5. **This README.** Add or update the lab's row in the [Labs](#labs) table (with its imodule link) and
   its images in the [Docker Hub images](#docker-hub-images) table.

## Updating a lab

Change the files in the lab's folder and push; its CI checks the change. When the students need the
new version, publish the images again (`publish.py -d`) and run the `imodule` workflow, as in steps 3
and 4; it replaces both the lab's `<Name_Lab>.tar` and `imodule.tar` in the release. A lab that moved
into BRIDGE from a repository of its own also needs the new `imodule.tar` in that repository's release
(for the DDoS lab: the archived `anlam-net/DDoS_Lab`, see [`DDoS_Lab/README.md`](DDoS_Lab/README.md)),
because students who installed it from the old URL update from there.

Labtainer never refreshes an installed lab by itself. Students who installed an earlier version update
it with

```bash
stoplab <lab>          # saves the work in ~/labtainer_xfer/<lab>
imodule -u             # downloads the new lab definitions (config/, instr_config/, docs/)
removelab.py <lab>     # deletes the old containers and images
labtainer -r <lab>     # downloads the new images and starts the lab
```

and instructors run `imodule -u` before `gradelab`.

## License

[MIT](LICENSE). Every lab folder carries its own `LICENSE` with the authors of the lab and the terms of
the parts it takes from other projects.
