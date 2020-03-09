```ruby
create_table "packages", force: :cascade do |t|
  t.string "url", null: false
  t.text "online_description"
  t.string "license_key"
  t.integer "stars"
  t.integer "number_of_forks"
  t.string "parent_url"
  t.boolean "force_repository_reset", default: false, null: false
  t.boolean "force_repository_update", default: true, null: false
  t.boolean "force_local_metadata_update", default: true, null: false
  t.boolean "force_online_metadata_update", default: true, null: false
  t.datetime "repository_changed_at"
  t.datetime "local_metadata_updated_at"
  t.datetime "online_metadata_updated_at"
  t.datetime "created_at", null: false
  t.datetime "updated_at", null: false
  t.boolean "failing_repository", default: false, null: false
  t.boolean "failing_online_metadata", default: false, null: false
  t.string "repository_error_message"
  t.string "online_metadata_error_message"
  t.datetime "repository_checked_at"
  t.string "local_metadata_error_message"
  t.index ["online_description"], name: "index_packages_on_online_description"
  t.index ["url"], name: "index_packages_on_url"
end

create_table "package_versions", force: :cascade do |t|
  t.bigint "package_id"
  t.string "tag_name"
  t.datetime "released_at"
  t.string "oid"
  t.datetime "created_at", null: false
  t.datetime "updated_at", null: false
  t.string "branch_name"
  t.boolean "package_manifest_exists"
  t.string "package_name"
  t.text "package_description"
  t.integer "swift_versions_source"
  t.string "supported_macos_version"
  t.string "supported_ios_version"
  t.string "supported_watchos_version"
  t.string "supported_tvos_version"
  t.string "xcode_project_file"
  t.string "xcode_project_file_candidates"
  t.datetime "local_metadata_updated_at"
  t.boolean "failing", default: false, null: false
  t.string "manifest_error_message"
  t.string "xcodeproj_error_message"
  t.string "checkout_error_message"
  t.index ["package_description"], name: "index_package_versions_on_package_description"
  t.index ["package_id"], name: "index_package_versions_on_package_id"
  t.index ["package_name"], name: "index_package_versions_on_package_name"
end

create_table "package_version_products", force: :cascade do |t|
  t.bigint "package_version_id"
  t.string "name", null: false
  t.integer "kind", null: false
  t.datetime "created_at", null: false
  t.datetime "updated_at", null: false
  t.index ["package_version_id"], name: "index_package_version_products_on_package_version_id"
end

create_table "package_authors", force: :cascade do |t|
  t.bigint "package_id", null: false
  t.bigint "author_id", null: false
  t.datetime "created_at", null: false
  t.datetime "updated_at", null: false
  t.index ["author_id"], name: "index_package_authors_on_author_id"
  t.index ["package_id"], name: "index_package_authors_on_package_id"
end

create_table "authors", force: :cascade do |t|
  t.string "github_username", null: false
  t.string "name"
  t.datetime "created_at", null: false
  t.datetime "updated_at", null: false
  t.index ["github_username"], name: "index_authors_on_github_username"
end

create_table "package_version_swift_versions", force: :cascade do |t|
  t.bigint "package_version_id"
  t.bigint "swift_version_id"
  t.datetime "created_at", null: false
  t.datetime "updated_at", null: false
  t.index ["package_version_id"], name: "index_package_version_swift_versions_on_package_version_id"
  t.index ["swift_version_id"], name: "index_package_version_swift_versions_on_swift_version_id"
end

create_table "swift_versions", force: :cascade do |t|
  t.string "name", null: false
  t.datetime "created_at", null: false
  t.datetime "updated_at", null: false
end

create_table "search_logs", force: :cascade do |t|
  t.string "ip_hash"
  t.string "query", null: false
  t.string "click_url"
  t.datetime "created_at", null: false
end
```