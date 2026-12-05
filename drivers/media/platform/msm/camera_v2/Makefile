# The 3.18 Android build had every camera_v2 directory on the global include
# path. 4.19 kbuild scopes ccflags-y per directory, so propagate the header
# paths to all camera subdirectories (headers include each other across dirs).
subdir-ccflags-y += -I $(srctree)/drivers/media/platform/msm/camera_v2
subdir-ccflags-y += -I $(srctree)/drivers/media/platform/msm/camera_v2/sensor
subdir-ccflags-y += -I $(srctree)/drivers/media/platform/msm/camera_v2/sensor/io
subdir-ccflags-y += -I $(srctree)/drivers/media/platform/msm/camera_v2/sensor/cci
subdir-ccflags-y += -I $(srctree)/drivers/media/platform/msm/camera_v2/sensor/csid
subdir-ccflags-y += -I $(srctree)/drivers/media/platform/msm/camera_v2/sensor/csid/include
subdir-ccflags-y += -I $(srctree)/drivers/media/platform/msm/camera_v2/sensor/csiphy
subdir-ccflags-y += -I $(srctree)/drivers/media/platform/msm/camera_v2/sensor/csiphy/include
subdir-ccflags-y += -I $(srctree)/drivers/media/platform/msm/camera_v2/isp
subdir-ccflags-y += -I $(srctree)/drivers/media/platform/msm/camera_v2/ispif
subdir-ccflags-y += -I $(srctree)/drivers/media/platform/msm/camera_v2/common
subdir-ccflags-y += -I $(srctree)/drivers/media/platform/msm/camera_v2/camera
subdir-ccflags-y += -I $(srctree)/drivers/media/platform/msm/camera_v2/msm_vb2
subdir-ccflags-y += -I $(srctree)/drivers/media/platform/msm/camera_v2/msm_buf_mgr
subdir-ccflags-y += -I $(srctree)/drivers/media/platform/msm/camera_v2/pproc
subdir-ccflags-y += -I $(srctree)/drivers/media/platform/msm/camera_v2/pproc/cpp
subdir-ccflags-y += -I $(srctree)/drivers/media/platform/msm/camera_v2/pproc/vpe
subdir-ccflags-y += -I $(srctree)/drivers/media/platform/msm/camera_v2/jpeg_10
subdir-ccflags-y += -I $(srctree)/drivers/media/platform/msm/camera_v2/jpeg_dma
subdir-ccflags-y += -I $(srctree)/drivers/media/platform/msm/camera_v2/fd

# SPDX-License-Identifier: GPL-2.0-only
ccflags-y += -I $(srctree)/drivers/media/platform/msm/camera_v2
ccflags-y += -I $(srctree)/drivers/media/platform/msm/camera_v2/sensor
ccflags-y += -I $(srctree)/drivers/media/platform/msm/camera_v2/codecs
ccflags-y += -I $(srctree)/drivers/media/platform/msm/camera_v2/isp
ccflags-y += -I $(srctree)/drivers/media/platform/msm/camera_v2/pproc
ccflags-y += -I $(srctree)/drivers/media/platform/msm/camera_v2/msm_vb2
ccflags-y += -I $(srctree)/drivers/media/platform/msm/camera_v2/camera
ccflags-y += -I $(srctree)/drivers/media/platform/msm/camera_v2/jpeg_10
ccflags-y += -I $(srctree)/drivers/media/platform/msm/camera_v2/jpeg_dma
ccflags-y += -I $(srctree)/drivers/media/platform/msm/camera_v2/fd
ccflags-y += -I $(srctree)/drivers/media/platform/msm/camera_v2/common

obj-$(CONFIG_MSMB_CAMERA) += init.o

obj-$(CONFIG_MSMB_CAMERA) += common/
obj-$(CONFIG_MSMB_CAMERA) += msm.o
obj-$(CONFIG_MSMB_CAMERA) += camera/
obj-$(CONFIG_MSMB_CAMERA) += msm_vb2/
obj-$(CONFIG_MSMB_CAMERA) += sensor/
obj-$(CONFIG_MSMB_CAMERA) += pproc/
obj-$(CONFIG_MSMB_CAMERA) += isp/
obj-$(CONFIG_MSMB_CAMERA) += ispif/
obj-$(CONFIG_MSMB_JPEG) += jpeg_10/
obj-$(CONFIG_MSM_JPEGDMA) += jpeg_dma/
obj-$(CONFIG_MSMB_CAMERA) += msm_buf_mgr/
obj-$(CONFIG_MSM_FD) += fd/
