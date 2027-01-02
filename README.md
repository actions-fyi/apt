# apt.actions.fyi

Install actions-fyi tools with apt on Debian, Ubuntu and their relatives, on amd64 or arm64.

## Add the repository

You only need to do this once:

```sh
sudo install -d -m 755 /etc/apt/keyrings
sudo curl -fsSL https://apt.actions.fyi/actions-fyi.asc -o /etc/apt/keyrings/actions-fyi.asc
echo "deb [signed-by=/etc/apt/keyrings/actions-fyi.asc] https://apt.actions.fyi stable main" | sudo tee /etc/apt/sources.list.d/actions-fyi.list
sudo apt update
```

## Install a package

```sh
sudo apt install tuplip
```

New versions then arrive with your usual `sudo apt upgrade`.

| Package | What it does | Suite |
| --- | --- | --- |
| [`tuplip`](https://github.com/actions-fyi/tuplip) | Generates, checks and pushes Docker tags | `stable` |
| [`hvmc`](https://github.com/actions-fyi/hvmc) | Coordinates memory between Hyper-V hosts and guests | `prerelease` |

## Get pre-releases

Release candidates are in a suite of their own. Add it next to `stable`:

```sh
echo "deb [signed-by=/etc/apt/keyrings/actions-fyi.asc] https://apt.actions.fyi prerelease main" | sudo tee -a /etc/apt/sources.list.d/actions-fyi.list
sudo apt update
```

With both suites, apt installs whichever version is newer, so this can also move your stable packages to a release candidate.

## Check the key

`gpg --show-keys /etc/apt/keyrings/actions-fyi.asc` should print this fingerprint:

```text
104CFF17376EC4CDFC797E1A93C2981685216DBF
```

If a download fails or apt reports an expired index, look at [status.apt.actions.fyi](https://status.apt.actions.fyi).
