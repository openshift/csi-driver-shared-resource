FROM registry.redhat.io/ubi9/go-toolset@sha256:03becdb9dd4e40dc65cd68fdf2c97e3a9ea513ef68990de6438ce67909c62d5d AS builder

ENV GOEXPERIMENT=strictfipsruntime

COPY . .

RUN rm -f /vendor/k8s.io/apimachinery/pkg/util/managedfields/pod.yaml

RUN CGO_ENABLED=1 GO111MODULE=on go build -a -mod=vendor -ldflags="-s -w" -tags="strictfipsruntime" -o /tmp/shared-resource-csi-driver ./cmd/csidriver

FROM registry.redhat.io/ubi9/ubi-minimal-pqc@sha256:96833aa91862c13fe3a2df8c09c6321d5e71619bff1179ee1d71251174188c4a

RUN \
  microdnf --assumeyes --nodocs install util-linux && \
  microdnf clean all && \
  rm -rf /var/cache/yum

WORKDIR /

COPY --from=builder /tmp/shared-resource-csi-driver .
COPY LICENSE /licenses/

ENTRYPOINT ["./shared-resource-csi-driver"]

LABEL \
	com.redhat.component="shared-resource-csi-driver" \
	cpe="cpe:/a:redhat:openshift_pipelines:1.25::el9" \
	description="Red Hat OpenShift Pipelines Shared Resource CSI Driver" \
	distribution-scope="public" \
	io.k8s.description="Red Hat OpenShift Pipelines Shared Resource CSI Driver" \
	io.k8s.display-name="Red Hat OpenShift Pipelines Shared Resource CSI Driver" \
	io.openshift.tags="pipelines,shared-resources,csi-driver" \
	maintainer="openshift-builds@redhat.com" \
	name="openshift-pipelines/shared-resource-csi-driver-rhel9" \
	release="1" \
	summary="Red Hat OpenShift Pipelines Shared Resource CSI Driver" \
	url="https://github.com/openshift/csi-driver-shared-resource" \
	vendor="Red Hat, Inc." \
	version="v1.25.0"
