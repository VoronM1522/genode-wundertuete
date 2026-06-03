# Components enriching the Genode ecosystem

This repository contains various (pet-)projects that may complement the
Genode OS Framework (https://genode.org) with additional functionality.

CAUTION: They are maintained when time permits and stable versions relate
         to the corresponding Sculpt OS release.

# Usage

To use it, you first need to obtain a clone of Genode:

> git clone https://github.com/genodelabs/genode.git genode

Now, clone the _genode-wundertuete.git_ repository to _genode/repos/wundertuete:

> git clone https://codeberg.org/jws/genode-wundertuete.git genode/repos/wundertuete

Adjust the build-directory configuration to make use of the repository by adding
the following line:

> REPOSITORIES += $(GENODE_DIR)/repos/wundertüte


# License

Genode-specific code is provided under Genode's regular open-source license,
which is AGPLv3 + open-source linking exception. This code is also available
under a commercial license offered by Genode Labs.

For code ported from other projects - e.g., device drivers ported from the
Linux kernel - the license of the originating upstream project applies.

Please refer to the individual file headers for detailed information and
check the license in the corresponding .port files.
