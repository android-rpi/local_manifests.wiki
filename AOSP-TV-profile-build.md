For all the device configuration included in this local_manifests xml,
TV profile is selected rather than Tablet or Phone profile.
To do this, frameworks resource overlay files under /device/google/atv/overlay
are referenced.

To build the image for Tablet or Phone profile (To enable navigation bar etc),
Revert back these to frameworks default resources.
Or refer to AOSP's non-TV build targets under /device folder.


