ifdef PATCH_CIRRUS
snd-hda-codec-cirrus-objs :=	patch_cirrus.o
obj-$(CONFIG_SND_HDA_CODEC_CIRRUS) += snd-hda-codec-cirrus.o
else
snd-hda-codec-cs8409-objs :=    patch_cs8409.o patch_cs8409-tables.o
obj-$(CONFIG_SND_HDA_CODEC_CS8409) += snd-hda-codec-cs8409.o
endif

# Debian stable kernels may backport the HDA jack-table linked-list API.
# Detect the API from the exact kernel headers used for this DKMS build.
hda_jacktbl_list := $(shell grep -qs jacktbl_last $(srctree)/include/sound/hda_codec.h && echo y)
ifeq ($(hda_jacktbl_list),y)
ccflags-y += -DHDA_JACKTBL_LIST
endif
