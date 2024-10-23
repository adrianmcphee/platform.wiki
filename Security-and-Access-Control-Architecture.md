# Security and Access Control Architecture

This page explains the access control architecture for managing products and roles within the platform. The system supports multiple visibility levels for products, allowing fine-grained access control based on user roles within the organisation and product-specific assignments.

## Product Visibility Levels
Products have a `visibility` attribute that determines who can view and interact with them. The following visibility options are available:

| **Visibility**  | **Description**                                                                                           |
|-----------------|-----------------------------------------------------------------------------------------------------------|
| **GLOBAL**      | The product is visible to all users within the instance (for public instances, this means anyone can view). |
| **ORG_ONLY**    | The product is visible only to members of the associated organisation.                                      |
| **RESTRICTED**  | The product is visible only to organisation members who also have an explicit `ProductRoleAssignment`.      |

## ProductRoleAssignment
`ProductRoleAssignment` defines the roles and permissions a person has over a specific product. The available roles are:

| **Role**   | **Description**                                                                                                 | **Permissions**                                                                                                                                               |
|------------|-----------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **MEMBER** | Active participant in product content creation and collaboration.                                               | Can contribute to product tasks and content (e.g., adding tasks, writing updates). Cannot manage product settings, visibility, or assign roles to others.       |
| **MANAGER**| Oversees product management and contributors.                                                                   | Can manage contributors, modify product settings, and assign `MEMBER` roles. Cannot change product visibility or assign `MANAGER` or `ADMIN` roles.            |
| **ADMIN**  | Full control over the product, including visibility, roles, and settings.                                        | Full control over product settings, visibility (e.g., switching between `GLOBAL`, `ORG_ONLY`, and `RESTRICTED`), role assignments (including admins), and deletion of the product. |

## OrganisationPersonRoleAssignment
`OrganisationPersonRoleAssignment` defines a person's relationship to an organisation and is used to control access to organisation-specific products. The following roles exist:

| **Role**   | **Description**                                                                                                 | **Permissions**                                                                                                                                               |
|------------|-----------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **OWNER**  | Full control over the organisation and its products.                                                            | Can manage everything within the organisation, including products, members, and organisational settings.                                                      |
| **MANAGER**| Can manage products and members of the organisation but without the highest-level privileges.                   | Can manage organisation members and assign roles, but cannot delete the organisation or transfer ownership.                                                    |
| **MEMBER** | General role within the organisation, allowing access to org-specific products based on product visibility.      | Can access `ORG_ONLY` products but cannot manage members or organisation settings. May require explicit `ProductRoleAssignment` to access `RESTRICTED` products.|

## Access Control Scenarios

The platform supports multiple access control configurations based on the type of instance (public or private) and the product's visibility setting:

| **Scenario**                                              | **Platform Type**  | **Visibility**    | **Organisation Access**                         | **ProductRoleAssignment Access**           |
|-----------------------------------------------------------|--------------------|-------------------|------------------------------------------------|--------------------------------------------|
| Public marketplace with public products                   | Public Instance    | **GLOBAL**        | Not Applicable                                 | No role required for visibility.           |
| Organisation-specific products not visible publicly       | Public Instance    | **ORG_ONLY**      | All members of the organisation can view.      | Not required unless specific role is needed.|
| Restricted products (org members + explicit product role) | Public Instance    | **RESTRICTED**    | Only org members with a `ProductRoleAssignment`| Explicit role required to access the product.|
| Private instance with internal and restricted products    | Private Instance   | **GLOBAL**, **ORG_ONLY**, **RESTRICTED** | Similar to above, depending on product visibility. | Varies depending on access requirements.  |

## Security Considerations
- **Global Products**: Products with `GLOBAL` visibility are accessible by all users within the platform, requiring no additional role assignments.
- **Organisation-Only Products**: Products with `ORG_ONLY` visibility are restricted to members of the organisation. This visibility is useful for internal projects not meant for public viewing.
- **Restricted Products**: Products with `RESTRICTED` visibility require both organisation membership and explicit role assignment (`ProductRoleAssignment`) to access. This configuration offers the highest level of access control for sensitive products.

This architecture ensures that access to products is carefully controlled, with clear distinctions between public, organisation-wide, and restricted access, based on both user roles and product visibility settings.
