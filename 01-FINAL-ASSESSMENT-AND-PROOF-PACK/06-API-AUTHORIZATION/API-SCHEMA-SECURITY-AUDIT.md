# SRGIT V19 — Deep Offline REST Schema Security Audit (`06-API-AUTHORIZATION/API-SCHEMA-SECURITY-AUDIT.md`)

> **Source Artifact:** `EVD-016-wpjson.json` (`421` routes across `22` namespaces) + `EVD-V19-010` + `EVD-V19-012`.  
> **Rule (`1.md` §14):** Presence in schema proves *registered attack surface and parameter schema (`P1`)* only — not unauthenticated exploitability without live `R1` or `R2` role verification.

## 1. Per-Namespace Route & Write-Method Distribution (`21` Namespaces)

| Namespace | Total Routes | Write Routes (`POST/PUT/PATCH/DELETE`) | Read-Only Routes | Total Schema Args |
|---|---:|---:|---:|---:|
| `wp/v2` | `124` | `71` | `53` | `1165` |
| `elementor/v1` | `76` | `44` | `32` | `170` |
| `yoast/v1` | `70` | `50` | `20` | `121` |
| `angie/v1` | `31` | `17` | `14` | `36` |
| `cookiez/v1` | `22` | `17` | `5` | `3` |
| `elementor-one/v1` | `18` | `15` | `3` | `24` |
| `image-optimizer/v1` | `16` | `12` | `4` | `3` |
| `ea11y/v1` | `9` | `6` | `3` | `3` |
| `elementor-pro/v1` | `8` | `4` | `4` | `15` |
| `wp-site-health/v1` | `8` | `0` | `8` | `2` |
| `contact-form-7/v1` | `6` | `3` | `3` | `2` |
| `wp-abilities/v1` | `6` | `1` | `5` | `15` |
| `elementor-hello-elementor/v1` | `5` | `1` | `4` | `2` |
| `wp-block-editor/v1` | `4` | `0` | `4` | `3` |
| `elementor-mcp-composer/v1.0.19` | `3` | `2` | `1` | `4` |
| `oembed/1.0` | `3` | `0` | `3` | `10` |
| `(root)` | `2` | `1` | `1` | `3` |
| `bsf-core/v1` | `2` | `1` | `1` | `4` |
| `elementor-ai/v1` | `2` | `0` | `2` | `2` |
| `elementor/v1/documents` | `2` | `1` | `1` | `3` |
| `elementor/v1/feedback` | `2` | `1` | `1` | `2` |
| `mcp` | `2` | `1` | `1` | `2` |

## 2. Sensitive Parameter & High-Impact Operation Inventory (`132` Highlighted Schema Routes)

| Route Path | Methods | Schema Parameters (Sample) | High-Interest Security Keywords |
|---|---|---|---|
| `/angie/v1/artifacts/(?P<artifact_id>[a-f0-9\-]+)/files` | `PATCH|PUT` | `artifact_id, elementor_preview_settings, files, version` | `files` |
| `/angie/v1/elementor-settings/supported-post-types` | `GET` | `` | `` |
| `/angie/v1/snippets` | `GET|POST` | `artifact_id, deployment_status, title, type, version` | `` |
| `/angie/v1/snippets/(?P<id>\d+)` | `DELETE` | `id` | `` |
| `/angie/v1/snippets/(?P<id>\d+)/artifact` | `PATCH|POST|PUT` | `artifact_id, id` | `` |
| `/angie/v1/snippets/(?P<id>\d+)/files` | `GET|PATCH|PUT` | `elementor_preview_settings, files, id, type` | `files` |
| `/angie/v1/snippets/(?P<id>\d+)/files/(?P<filename>.+)` | `GET` | `filename, id` | `filename` |
| `/angie/v1/snippets/(?P<id>\d+)/publish` | `POST` | `id` | `` |
| `/angie/v1/snippets/validate` | `POST` | `files` | `files` |
| `/angie/v1/super-admin/execute` | `POST` | `code` | `code` |
| `/angie/v1/super-admin/list` | `GET` | `path` | `path` |
| `/angie/v1/super-admin/opt-in` | `POST` | `` | `` |
| `/angie/v1/super-admin/read` | `GET` | `path` | `path` |
| `/angie/v1/super-admin/status` | `GET` | `` | `` |
| `/bsf-core/v1/license/activate` | `POST` | `license-key, product-id` | `license-key` |
| `/elementor-mcp-composer/v1.0.19` | `GET` | `context, namespace` | `` |
| `/elementor-mcp-composer/v1.0.19/mcp-credentials` | `POST` | `client` | `` |
| `/elementor-mcp-composer/v1.0.19/mcp-settings` | `GET|POST` | `enabled` | `` |
| `/elementor-one/v1/top-bar/feedback` | `POST` | `countryCode, description, product, subject, title` | `countryCode, description` |
| `/elementor-pro/v1/collection-loop/loop-preview` | `POST` | `document_id, element_id, query` | `query` |
| `/elementor-pro/v1/get-post-type-taxonomies` | `POST` | `post_type` | `` |
| `/elementor-pro/v1/posts-widget` | `GET` | `` | `` |
| `/elementor-pro/v1/refresh-loop` | `POST` | `pagination_base_url, post_id, widget_filters, widget_id, widget_model` | `pagination_base_url` |
| `/elementor/v1/form-submissions` | `DELETE|GET|PATCH|POST|PUT` | `after, before, context, force, form, ids, is_read, order, order_by, page` | `` |
| `/elementor/v1/form-submissions/(?P<id>[\d]+)` | `DELETE|GET|PATCH|POST|PUT` | `force, id, is_read, values` | `` |
| `/elementor/v1/form-submissions/export` | `GET` | `after, before, context, form, format, ids, order, order_by, page, per_page` | `` |
| `/elementor/v1/form-submissions/referer` | `GET` | `context, search, value` | `` |
| `/elementor/v1/form-submissions/restore` | `PATCH|POST|PUT` | `ids` | `` |
| `/elementor/v1/form-submissions/restore/(?P<id>[\d]+)` | `PATCH|POST|PUT` | `id` | `` |
| `/elementor/v1/global-classes/post` | `GET` | `context, post_id` | `` |
| `/elementor/v1/library/connect` | `DELETE|POST` | `token` | `token` |
| `/elementor/v1/notes` | `GET|POST` | `content, element_id, is_public, is_resolved, mentioned_usernames, only_relevant, only_unread, order, order_by, parent_id` | `mentioned_usernames, route_url` |
| `/elementor/v1/notes/(?P<id>[\d]+)` | `DELETE|GET|PATCH|POST|PUT` | `content, force, id, is_public, is_resolved, mentioned_usernames, status` | `mentioned_usernames` |
| `/elementor/v1/notes/summary` | `GET` | `is_resolved, only_relevant, only_unread, order, order_by, parent_id, post_id, route_url, status` | `route_url` |
| `/elementor/v1/post` | `GET` | `excluded_types, included_types, is_public, items_count, keys_conversion_map, meta_query, search_in_content, tax_query, term` | `keys_conversion_map, meta_query, tax_query` |
| `/elementor/v1/site-navigation/add-new-post` | `POST` | `post_type` | `` |
| `/elementor/v1/site-navigation/recent-posts` | `GET` | `post__not_in, post_type, posts_per_page` | `` |
| `/elementor/v1/term` | `GET` | `excluded_types, hide_empty, included_types, items_count, keys_conversion_map, meta_query, term` | `keys_conversion_map, meta_query` |
| `/elementor/v1/user` | `GET` | `items_count, keys_conversion_map, term` | `keys_conversion_map` |
| `/mcp` | `GET` | `context, namespace` | `` |
| `/mcp/mcp-adapter-default-server` | `DELETE|GET|POST` | `` | `` |
| `/oembed/1.0/embed` | `GET` | `format, maxwidth, url` | `url` |
| `/oembed/1.0/proxy` | `GET` | `discover, format, maxheight, maxwidth, url` | `url` |
| `/wp-abilities/v1` | `GET` | `context, namespace` | `` |
| `/wp-abilities/v1/abilities` | `GET` | `category, context, meta, namespace, page, per_page` | `` |
| `/wp-abilities/v1/abilities/(?P<name>[a-zA-Z0-9\-\/]+)` | `GET` | `name` | `` |
| `/wp-abilities/v1/abilities/(?P<name>[a-zA-Z0-9\-\/]+?)/run` | `DELETE|GET|PATCH|POST|PUT` | `input, name` | `` |
| `/wp-abilities/v1/categories` | `GET` | `context, page, per_page` | `` |
| `/wp-abilities/v1/categories/(?P<slug>[a-z0-9]+(?:-[a-z0-9]+)*)` | `GET` | `slug` | `` |
| `/wp-block-editor/v1/url-details` | `GET` | `url` | `url` |
| `/wp/v2/blocks` | `GET|POST` | `after, before, content, context, date, date_gmt, excerpt, exclude, include, meta` | `password` |
| `/wp/v2/blocks/(?P<id>[\d]+)` | `DELETE|GET|PATCH|POST|PUT` | `content, context, date, date_gmt, excerpt, excerpt_length, force, id, meta, password` | `password` |
| `/wp/v2/blocks/(?P<id>[\d]+)/autosaves` | `GET|POST` | `content, context, date, date_gmt, excerpt, meta, parent, password, slug, status` | `password` |
| `/wp/v2/categories` | `GET|POST` | `context, description, exclude, hide_empty, include, meta, name, order, orderby, page` | `description` |
| `/wp/v2/categories/(?P<id>[\d]+)` | `DELETE|GET|PATCH|POST|PUT` | `context, description, force, id, meta, name, parent, slug` | `description` |
| `/wp/v2/comments` | `GET|POST` | `after, author, author_email, author_exclude, author_ip, author_name, author_url, author_user_agent, before, content` | `author_email, author_url, author_user_agent, password` |
| `/wp/v2/comments/(?P<id>[\d]+)` | `DELETE|GET|PATCH|POST|PUT` | `author, author_email, author_ip, author_name, author_url, author_user_agent, content, context, date, date_gmt` | `author_email, author_url, author_user_agent, password` |
| `/wp/v2/e-floating-buttons` | `GET|POST` | `after, author, author_exclude, before, comment_status, content, context, date, date_gmt, excerpt` | `password` |
| `/wp/v2/e-floating-buttons/(?P<id>[\d]+)` | `DELETE|GET|PATCH|POST|PUT` | `author, comment_status, content, context, date, date_gmt, excerpt, excerpt_length, featured_media, force` | `password` |
| `/wp/v2/e-floating-buttons/(?P<id>[\d]+)/autosaves` | `GET|POST` | `author, comment_status, content, context, date, date_gmt, excerpt, featured_media, format, menu_order` | `password` |
| `/wp/v2/elementor_library` | `GET|POST` | `after, author, author_exclude, before, context, date, date_gmt, exclude, featured_media, include` | `password` |
| `/wp/v2/elementor_library/(?P<id>[\d]+)` | `DELETE|GET|PATCH|POST|PUT` | `author, context, date, date_gmt, featured_media, force, id, meta, password, slug` | `password` |
| `/wp/v2/elementor_snippet` | `GET|POST` | `after, author, author_exclude, before, context, date, date_gmt, exclude, include, meta` | `password` |
| `/wp/v2/elementor_snippet/(?P<id>[\d]+)` | `DELETE|GET|PATCH|POST|PUT` | `author, context, date, date_gmt, force, id, meta, password, slug, status` | `password` |
| `/wp/v2/media` | `GET|POST` | `after, alt_text, author, author_exclude, before, caption, comment_status, context, convert_format, date` | `description, url` |
| `/wp/v2/media/(?P<id>[\d]+)` | `DELETE|GET|PATCH|POST|PUT` | `alt_text, author, caption, comment_status, context, date, date_gmt, description, featured_media, force` | `description` |
| `/wp/v2/media/(?P<id>[\d]+)/edit` | `POST` | `alt_text, caption, description, height, modifiers, post, rotation, src, title, width` | `description` |
| `/wp/v2/media/(?P<id>[\d]+)/post-process` | `POST` | `action, id` | `` |
| `/wp/v2/menu-items` | `GET|POST` | `after, attr_title, before, classes, context, description, exclude, include, menu_order, menus` | `description, url` |
| `/wp/v2/menu-items/(?P<id>[\d]+)` | `DELETE|GET|PATCH|POST|PUT` | `attr_title, classes, context, description, force, id, menu_order, menus, meta, object` | `description, url` |
| `/wp/v2/menu-items/(?P<id>[\d]+)/autosaves` | `GET|POST` | `attr_title, classes, context, description, menu_order, menus, meta, object, object_id, parent` | `description, url` |
| `/wp/v2/menus` | `GET|POST` | `auto_add, context, description, exclude, hide_empty, include, locations, meta, name, offset` | `description` |
| `/wp/v2/menus/(?P<id>[\d]+)` | `DELETE|GET|PATCH|POST|PUT` | `auto_add, context, description, force, id, locations, meta, name, slug` | `description` |
| `/wp/v2/navigation` | `GET|POST` | `after, before, content, context, date, date_gmt, exclude, include, modified_after, modified_before` | `password` |
| `/wp/v2/navigation/(?P<id>[\d]+)` | `DELETE|GET|PATCH|POST|PUT` | `content, context, date, date_gmt, force, id, password, slug, status, template` | `password` |
| `/wp/v2/navigation/(?P<id>[\d]+)/autosaves` | `GET|POST` | `content, context, date, date_gmt, parent, password, slug, status, template, title` | `password` |
| `/wp/v2/pages` | `GET|POST` | `after, author, author_exclude, before, comment_status, content, context, date, date_gmt, excerpt` | `password` |
| `/wp/v2/pages/(?P<id>[\d]+)` | `DELETE|GET|PATCH|POST|PUT` | `author, comment_status, content, context, date, date_gmt, excerpt, excerpt_length, featured_media, force` | `password` |
| `/wp/v2/pages/(?P<id>[\d]+)/autosaves` | `GET|POST` | `author, comment_status, content, context, date, date_gmt, excerpt, featured_media, menu_order, meta` | `password` |
| `/wp/v2/pattern-directory/patterns` | `GET` | `category, context, keyword, offset, order, orderby, page, per_page, search, slug` | `keyword` |
| `/wp/v2/posts` | `GET|POST` | `after, author, author_exclude, before, categories, categories_exclude, comment_status, content, context, date` | `password` |
| `/wp/v2/posts/(?P<id>[\d]+)` | `DELETE|GET|PATCH|POST|PUT` | `author, categories, comment_status, content, context, date, date_gmt, excerpt, excerpt_length, featured_media` | `password` |
| `/wp/v2/posts/(?P<id>[\d]+)/autosaves` | `GET|POST` | `author, categories, comment_status, content, context, date, date_gmt, excerpt, featured_media, format` | `password` |
| `/wp/v2/posts/(?P<parent>[\d]+)/autosaves/(?P<id>[\d]+)` | `GET` | `context, id, parent` | `` |
| `/wp/v2/posts/(?P<parent>[\d]+)/revisions` | `GET` | `context, exclude, include, offset, order, orderby, page, parent, per_page, search` | `` |
| `/wp/v2/posts/(?P<parent>[\d]+)/revisions/(?P<id>[\d]+)` | `DELETE|GET` | `context, force, id, parent` | `` |
| `/wp/v2/settings` | `GET|PATCH|POST|PUT` | `cookiez_review_data, date_format, default_category, default_comment_status, default_ping_status, default_post_format, description, ea11y_accessibility_statement_data, ea11y_analytics_enabled, ea11y_close_get_started_modal` | `description, ea11y_unfiltered_files_upload, elementor_one_dismiss_elementor_one_subscription_alert, email, hello_elementor_settings_description_meta_tag, url` |
| `/wp/v2/tags` | `GET|POST` | `context, description, exclude, hide_empty, include, meta, name, offset, order, orderby` | `description` |
| `/wp/v2/tags/(?P<id>[\d]+)` | `DELETE|GET|PATCH|POST|PUT` | `context, description, force, id, meta, name, slug` | `description` |
| `/wp/v2/template-parts` | `GET|POST` | `area, author, content, context, description, post_type, slug, status, theme, title` | `description` |
| `/wp/v2/template-parts/(?P<id>([^\/:<>\*\?"\|]+(?:\/[^\/:<>\*\?"\|]+)?)[\/\w%-]+)` | `DELETE|GET|PATCH|POST|PUT` | `area, author, content, context, description, force, id, slug, status, theme` | `description` |
| `/wp/v2/template-parts/(?P<id>([^\/:<>\*\?"\|]+(?:\/[^\/:<>\*\?"\|]+)?)[\/\w%-]+)/autosaves` | `GET|POST` | `area, author, content, context, description, id, slug, status, theme, title` | `description` |
| `/wp/v2/templates` | `GET|POST` | `area, author, content, context, description, post_type, slug, status, theme, title` | `description` |
| `/wp/v2/templates/(?P<id>([^\/:<>\*\?"\|]+(?:\/[^\/:<>\*\?"\|]+)?)[\/\w%-]+)` | `DELETE|GET|PATCH|POST|PUT` | `author, content, context, description, force, id, slug, status, theme, title` | `description` |
| `/wp/v2/templates/(?P<id>([^\/:<>\*\?"\|]+(?:\/[^\/:<>\*\?"\|]+)?)[\/\w%-]+)/autosaves` | `GET|POST` | `author, content, context, description, id, slug, status, theme, title, type` | `description` |
| `/wp/v2/users` | `GET|POST` | `capabilities, context, description, elementor_introduction, email, exclude, first_name, has_published_posts, include, last_name` | `description, email, password, roles, url, username` |
| `/wp/v2/users/(?P<id>[\d]+)` | `DELETE|GET|PATCH|POST|PUT` | `context, description, elementor_introduction, email, first_name, force, id, last_name, locale, meta` | `description, email, password, roles, url, username` |
| `/wp/v2/users/(?P<user_id>(?:[\d]+|me))/application-passwords` | `DELETE|GET|POST` | `app_id, context, name` | `` |
| `/wp/v2/users/(?P<user_id>(?:[\d]+|me))/application-passwords/(?P<uuid>[\w\-]+)` | `DELETE|GET|PATCH|POST|PUT` | `app_id, context, name` | `` |
| `/wp/v2/users/(?P<user_id>(?:[\d]+|me))/application-passwords/introspect` | `GET` | `context` | `` |
| `/wp/v2/users/me` | `DELETE|GET|PATCH|POST|PUT` | `context, description, elementor_introduction, email, first_name, force, last_name, locale, meta, name` | `description, email, password, roles, url, username` |
| `/wp/v2/wp_pattern_category` | `GET|POST` | `context, description, exclude, hide_empty, include, meta, name, offset, order, orderby` | `description` |
| `/wp/v2/wp_pattern_category/(?P<id>[\d]+)` | `DELETE|GET|PATCH|POST|PUT` | `context, description, force, id, meta, name, slug` | `description` |
| `/yoast/v1/ai/optimize` | `POST` | `assessment, editor, focus_keyphrase, language, prompt_content, synonyms` | `focus_keyphrase` |
| `/yoast/v1/ai/summarize` | `POST` | `focus_keyphrase, language, prompt_content` | `focus_keyphrase` |
| `/yoast/v1/ai_generator/callback` | `POST` | `access_jwt, code_challenge, refresh_jwt, user_id` | `code_challenge, user_id` |
| `/yoast/v1/ai_generator/get_suggestions` | `POST` | `editor, focus_keyphrase, language, platform, prompt_content, type` | `focus_keyphrase` |
| `/yoast/v1/ai_generator/refresh_callback` | `POST` | `access_jwt, code_challenge, refresh_jwt, user_id` | `code_challenge, user_id` |
| `/yoast/v1/alerts/dismiss` | `POST` | `key` | `key` |
| `/yoast/v1/available_posts` | `GET` | `postType, search` | `` |
| `/yoast/v1/configuration/check_capability` | `GET` | `user_id` | `user_id` |
| `/yoast/v1/configuration/site_representation` | `POST` | `company_logo, company_logo_id, company_name, company_or_person, company_or_person_user_id, description, person_logo, person_logo_id` | `company_or_person_user_id, description` |
| `/yoast/v1/configuration/social_profiles` | `POST` | `facebook_site, other_social_urls, twitter_site` | `other_social_urls` |
| `/yoast/v1/file_size` | `GET` | `url` | `url` |
| `/yoast/v1/get_head` | `GET` | `url` | `url` |
| `/yoast/v1/indexing/post-type-archives` | `POST` | `` | `` |
| `/yoast/v1/indexing/posts` | `POST` | `` | `` |
| `/yoast/v1/link-indexing/posts` | `POST` | `` | `` |
| `/yoast/v1/new-content-type-visibility/dismiss-post-type` | `POST` | `postTypeName` | `` |
| `/yoast/v1/redirects` | `POST` | `format, ignore_warning, origin, target, type` | `` |
