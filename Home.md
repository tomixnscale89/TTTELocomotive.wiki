TTTELocomotive 2020
Specification and Implementation Guide (V1.1 Beta)

Introduction
This document is intended to aid TTTE content creators in converting and future-proofing their existing and new content to utilize the new 2020 script library. We’ve made several changes to how scripted content is managed, which has allowed us to compartmentalize certain components of the codebase and streamline the asset update process. We can now release bug fixes and feature updates for the script overnight to all content using the specification, without any update effort required from the content creator.

The new TTTELocomotive systems revolve around <kuid:414976:103304>. This KUID will be updated periodically via the DLS to manage all TTTE related features in a more consistent manner. All assets using the specification will utilize the feature set provided by the locally installed version of this KUID and its dependencies. When the user updates the TTTELocomotive asset, all associated content in their game will update their feature set as well.
As such, it is crucial that you always reference <kuid:414976:103304> rather than any newer “kuid2” version of the asset; when the normal “kuid” is referenced, Trainz will automatically use the latest version.
Also note that the names of any KUID table references must be exact - these strings are used by the script to obtain necessary asset references.