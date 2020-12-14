# COmanage Registry Dockerfile template
#
# Portions licensed to the University Corporation for Advanced Internet
# Development, Inc. ("UCAID") under one or more contributor license agreements.
# See the NOTICE file distributed with this work for additional information
# regarding copyright ownership.
#
# UCAID licenses this file to you under the Apache License, Version 2.0
# (the "License"); you may not use this file except in compliance with the
# License. You may obtain a copy of the License at:
#
# http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.
ARG COMANAGE_REGISTRY_VERSION=develop
ARG COMANAGE_REGISTRY_BASE_IMAGE_VERSION=1
FROM comanage-registry:${COMANAGE_REGISTRY_VERSION}-basic-auth-${COMANAGE_REGISTRY_BASE_IMAGE_VERSION}

ARG COMANAGE_REGISTRY_BASE_IMAGE_VERSION
ENV COMANAGE_REGISTRY_BASE_IMAGE_VERSION ${COMANAGE_REGISTRY_BASE_IMAGE_VERSION}
LABEL comanage_registry_base_image_version=${COMANAGE_REGISTRY_BASE_IMAGE_VERSION}

ARG CAKEPHP_DEBUGKIT_SRC_URL
ENV CAKEPHP_DEBUGKIT_SRC_URL=https://github.com/cakephp/debug_kit/zipball/2.2

RUN apt-get update && apt-get install -y unzip

RUN wget -O cakephp-debug_kit.zip ${CAKEPHP_DEBUGKIT_SRC_URL} \
    && unzip -d ${COMANAGE_REGISTRY_DIR}/app/Plugin cakephp-debug_kit.zip \
    && mv ${COMANAGE_REGISTRY_DIR}/app/Plugin/cakephp-debug_kit* ${COMANAGE_REGISTRY_DIR}/app/Plugin/DebugKit \
    && rm cakephp-debug_kit.zip \
    && apt-get purge -y unzip \
    && apt-get clean

COPY docker-comanage-entrypoint /usr/local/bin/
