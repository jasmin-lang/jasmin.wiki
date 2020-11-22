# Continuous Integration on gitlab.com

The repository at <https://gitlab.com/jasmin-lang/jasmin> is a mirror of the
main repository hosted on <https://github.com>. Its purpose is to enable the
continuous integration pipeline described in the `.gitlab-ci.yml` configuration
file.

## Dependency cache on cachix.org

Some of the build dependencies are distributed as source code.  Some pre-built
binaries are available from `cache.nixos.org`. Other dependencies are built
during the first step of the pipeline and the results are stored on an online
public cache described at <https://jasmin.cachix.org>.

A private signing key is required to write to this cache. It is stored as a
protected and masked variable, restricted to the `cachix` environment.  If
needed, the cache can be emptied or destroyed.  If the secret key needs to be
rotated, just create a fresh cache and update the value of the variable to the
new key.  (Using `gitlab.com` web interface, navigate to “Settings” → “CI / CD”
→ “Variables”.)

The corresponding public keys are written in the `.gitlab-ci.yml` file.
