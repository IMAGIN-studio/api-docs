# 🔍 zoomType

## zoomType: Controlling Vehicle Framing

The `zoomType` parameter is essential for controlling how the vehicle is scaled and framed within the output image canvas. Selecting the correct type ensures visual consistency across your platform, regardless of the vehicle's actual size or the angle being viewed.

### Parameter Usage

| **Parameter Name** | **Available Values**                 | **Default Value**              |
| ------------------ | ------------------------------------ | ------------------------------ |
| `zoomType`         | `relative`, `adaptive`, `fullscreen` | e.g., `adaptive` for 360° view |

You include the desired value in your `getImage` request: `...&zoomType=relative`.

### Zoom Type Breakdown

#### 1. `relative` (Consistent Sizing for Listings)

The `relative` zoom type ensures that all vehicle images maintain a consistent, proportionate size relative to each other, regardless of the individual model's actual physical dimensions.

| **Use Case**           | **Description**                                                                                                                                   |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| Vehicle Overview Pages | Ideal for side-by-side displays (e.g., search results or comparison tools), guaranteeing a uniform appearance and layout across different models. |
| Catalog Listings       | Maintains consistent image sizing across a product catalog, contributing to a clean, organized, and professional layout.                          |

#### 2. `adaptive` (Consistent Sizing for 360° Spinners)

The `adaptive` zoom type intelligently maximizes the vehicle's size within the available display space while dynamically preserving its natural proportions across all viewing angles. This is the standard setting for interactive experiences.

| **Use Case**     | **Description**                                                                                                                                     |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| 360° Spinners    | This is the default for 360° views (`angle=200` to `angle=231`), ensuring the vehicle appears consistently sized and smooth as the user rotates it. |
| Dynamic Displays | Perfect when your layout needs to adjust image sizes based on available screen space while always maintaining the car's proportional view.          |

#### 3. `fullscreen` (Maximum Visual Impact)

The `fullscreen` zoom type maximizes the vehicle image to fill the entire available canvas, prioritizing the vehicle's visual presence and detail over consistent sizing with other elements.

| **Use Case**           | **Description**                                                                                                              |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Detailed Product Pages | Allows users to appreciate the car's features and design with maximum clarity and impact on individual vehicle detail pages. |
| Hero Images & Banners  | Recommended when you need the vehicle to dominate the visual space and create an immediate, striking impression.             |

By understanding these distinctions, you can select the `zoomType` that best aligns with your design goals and enhances the user's experience on your platform.

### \&zoomType=relative

<figure><img src="https://cdn.imagin.studio/s/RyCVf85vkS9OaohB9DZ_vEZ7tUT6NSf9QHpyXfQ_j6keZidOvT-2I28ynm_sRLC0RmqKdPo_K7daMpAavT8tv0Zjrkj1NSfmSjzaRPQ2J7d1bo5A-jw25lBu2kv0NjuISnWZFK90L7RHavdwkDMw5hE__h69Ii2sRn2oW_pqLOZGO5lK72MruAVMjnv2bMy_2UECTW-9_MrpIaogE6yAt_VNulUfvGybmU3yMSqtice0FbpJO9zd_6RAphkb0PxaiU2rBW_4-I69KeZkP4T0t::" alt=""><figcaption></figcaption></figure>

### \&zoomType=fullscreen

<figure><img src="https://cdn.imagin.studio/s/Iyeo9T9irCdWcpBZ7C5npF4vrVziYz_lWC2XRewnP7EGfolWpSc7qF4qhlz0_jdsX3KId-KsM69CKo0CpSf1p157tlA1Le3-UiTCXOwuP69tdpZY4iQL_i52wlPsLkiQUEm2BDLdsN6xfeoho5iso_gly1galOjW0XmWwQ-IjNP5ee4FS9zgzoB1jlljudzfuSGeLQ_dnKqJQcpAc8zg15Ut2jV_3Az5US2SU_rN6aVIddopW7y9n8Qgxnl7sJw66S3LZV_YmNjZYZYFU7WywIFQ::" alt=""><figcaption></figcaption></figure>

### \&zoomType=adaptive

<figure><img src="https://cdn.imagin.studio/s/VUllPBFpSR5BZYdO-zlws0l0ukv1Oijy-GCAUk91KKb7MJ5BsjAsv0k9kUvjeyC7YPGWfYPUwJLh9PZoVsjBIsCJsoUf6OijpRTPVS_s5KLh6YYFP9TM56V9h1UT7OTSHRXqWG6B7ILu5ZZ9_8Tw_SOkwwRGyLSKjZUmnVPU0I-lybJZF4C8ktwp0gU_5YCD5X3CcVOBwPbVHZYcL5C8i8lxhmkjgFCnpXHODRaRtfuIKYZ1B-Dhw5h-FJkn7QxmtXInOMPBHPaBFdpYA7jIi::" alt=""><figcaption></figcaption></figure>
