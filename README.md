# HMS B2B Operations

Referensi desain **Handover Management System** dari Google Stitch. Folder `design-reference/` memuat 160 tampilan HTML dan satu panduan desain. Setiap folder layar berisi `code.html`. Beberapa file memperlihatkan keadaan berbeda dari fitur yang sama, seperti dialog, validasi, proses unggah, dan pemulihan saat koneksi terputus.

## Mulai dari sini

1. Baca [panduan warna, tipografi, jarak, dan komponen](design-reference/stitch_hms_design_system_shell/hms_b2b_operations_design_system.md).
2. Gunakan **34 tampilan khusus HP** di bawah sebagai acuan utama untuk pengguna ponsel. Nama foldernya diawali `m_`.
3. Cocokkan alurnya dengan referensi lain untuk layar lebar dan kondisi tambahan. Gunakan jalur file di indeks ini karena sebagian tautan dalam HTML asli mengacu pada nama hasil ekspor yang berbeda.

Nama, angka, dan status pada layar adalah contoh tampilan. Jangan menggunakannya untuk mengisi data produksi. Sebagian font, ikon, dan gambar dimuat dari layanan eksternal.

## Referensi HP

| Fitur | Tampilan |
| --- | --- |
| Login dan akses | [Divisi](design-reference/stitch_hms_design_system_shell/m_l01_mobile_login_divisi/code.html) · [Owner](design-reference/stitch_hms_design_system_shell/m_l02_mobile_login_owner/code.html) · [Warehouse dan PIC](design-reference/stitch_hms_design_system_shell/m_l03_mobile_warehouse_pic_selection/code.html) · [Tidak ada PIC aktif](design-reference/stitch_hms_design_system_shell/m_l03.02_mobile_no_active_pic_state/code.html) |
| Navigasi | [Halaman utama](design-reference/stitch_hms_design_system_shell/m_d01.01_mobile_application_shell/code.html) · [Profil](design-reference/stitch_hms_design_system_shell/m_d01.02_mobile_user_profile_menu/code.html) · [Pencarian menu](design-reference/stitch_hms_design_system_shell/m_d01.03_mobile_smart_menu_search/code.html) |
| Dashboard | [Owner](design-reference/stitch_hms_design_system_shell/m_d02.01_mobile_owner_dashboard/code.html) · [Inbound](design-reference/stitch_hms_design_system_shell/m_d02.02_mobile_inbound_dashboard/code.html) · [Outbound](design-reference/stitch_hms_design_system_shell/m_d02.03_mobile_outbound_dashboard/code.html) |
| Internal | [Input SPK](design-reference/stitch_hms_design_system_shell/m_d03.01_mobile_internal_handover/code.html) · [Impor Excel](design-reference/stitch_hms_design_system_shell/m_d03.02_mobile_internal_upload_excel/code.html) |
| Instan | [Vendor terdaftar](design-reference/stitch_hms_design_system_shell/m_d04.01_mobile_instan_handover/code.html) · [Vendor lain](design-reference/stitch_hms_design_system_shell/m_d04.02_mobile_instan_other_vendor/code.html) |
| Eksternal | [Input SPK](design-reference/stitch_hms_design_system_shell/m_d05.01_mobile_eksternal_handover/code.html) · [Unggah manifest](design-reference/stitch_hms_design_system_shell/m_d05.02_mobile_eksternal_upload_manifest/code.html) |
| Serah terima | [Review](design-reference/stitch_hms_design_system_shell/m_d06.01_mobile_handover_review/code.html) · [Unggah bukti](design-reference/stitch_hms_design_system_shell/m_d06.02_mobile_upload_evidence/code.html) · [Selesai](design-reference/stitch_hms_design_system_shell/m_d06.03_mobile_handover_finish/code.html) |
| Kendala transaksi | [Dokumen bermasalah](design-reference/stitch_hms_design_system_shell/m_d06.04_mobile_review_duplicate_invalid/code.html) · [Unggah ulang](design-reference/stitch_hms_design_system_shell/m_d06.05_mobile_upload_failed_recovery/code.html) · [WhatsApp gagal](design-reference/stitch_hms_design_system_shell/m_d06.06_mobile_finish_wa_failed_retry/code.html) |
| POD History | [Riwayat](design-reference/stitch_hms_design_system_shell/m_d07.01_mobile_pod_history/code.html) · [Detail](design-reference/stitch_hms_design_system_shell/m_d07.02_mobile_pod_detail/code.html) · [Foto ukuran penuh](design-reference/stitch_hms_design_system_shell/m_d07.03_mobile_fullsize_evidence_preview/code.html) · [Filter dan pencarian batch](design-reference/stitch_hms_design_system_shell/m_d07.04_mobile_pod_batch_search_filter/code.html) |
| Pengaturan | [Konfigurasi](design-reference/stitch_hms_design_system_shell/m_d08.01_mobile_central_configuration/code.html) · [Master Vendor](design-reference/stitch_hms_design_system_shell/m_d08.02_mobile_master_vendor/code.html) · [Template WA dan email](design-reference/stitch_hms_design_system_shell/m_d09.01_mobile_smart_template_wa_email/code.html) |
| Tim dan akses | [Master Team](design-reference/stitch_hms_design_system_shell/m_d10.01_mobile_master_team_role/code.html) · [Edit pengguna](design-reference/stitch_hms_design_system_shell/m_d10.02_mobile_tambah_edit_user/code.html) · [Izin per peran](design-reference/stitch_hms_design_system_shell/m_d10.03_mobile_role_permission_matrix/code.html) |
| Audit Trail | [Riwayat audit](design-reference/stitch_hms_design_system_shell/m_d11.01_mobile_audit_trail/code.html) · [Perbandingan perubahan](design-reference/stitch_hms_design_system_shell/m_d11.02_mobile_audit_detail_diff/code.html) |

## Perbedaan yang perlu diperiksa

- Form Instan di HP menampilkan SPK/DO. Referensi desktop D04.01 menampilkan RP/RM dan subjek email.
- Form Internal di HP memuat divisi dan PIC penerima. D03.03 memuat nama driver.
- Contoh batas foto berbeda antarlayar. Periksa D08.04 saat menentukan aturan unggah.

## Referensi lain

Bagian ini memuat 126 tampilan tambahan, termasuk varian responsif, tampilan desktop, dialog, dan keadaan saat terjadi kesalahan.

<details>
<summary>Login dan dashboard (8)</summary>

- [inbound dashboard HMS](design-reference/stitch_hms_design_system_shell/inbound_dashboard_hms/code.html)
- [L01 · login divisi](design-reference/stitch_hms_design_system_shell/l01_login_divisi/code.html)
- [L02 · login owner](design-reference/stitch_hms_design_system_shell/l02_login_owner/code.html)
- [L03 · warehouse PIC selection](design-reference/stitch_hms_design_system_shell/l03_warehouse_pic_selection/code.html)
- [L04 · operational dashboard](design-reference/stitch_hms_design_system_shell/l04_operational_dashboard/code.html)
- [L05 · owner dashboard](design-reference/stitch_hms_design_system_shell/l05_owner_dashboard/code.html)
- [outbound dashboard HMS](design-reference/stitch_hms_design_system_shell/outbound_dashboard_hms/code.html)
- [owner dashboard HMS](design-reference/stitch_hms_design_system_shell/owner_dashboard_hms/code.html)

</details>

<details>
<summary>D03 · Internal (10)</summary>

- [D03.01 · handover initial state](design-reference/stitch_hms_design_system_shell/d03.01_handover_initial_state/code.html)
- [D03.02 · internal method selection](design-reference/stitch_hms_design_system_shell/d03.02_internal_method_selection/code.html)
- [D03.03 · internal input SPK](design-reference/stitch_hms_design_system_shell/d03.03_internal_input_spk/code.html)
- [D03.04A · internal import Excel button](design-reference/stitch_hms_design_system_shell/d03.04a_internal_import_excel_button/code.html)
- [D03.04B · internal upload Excel modal](design-reference/stitch_hms_design_system_shell/d03.04b_internal_upload_excel_modal/code.html)
- [D03.04C · internal Excel selected state](design-reference/stitch_hms_design_system_shell/d03.04c_internal_excel_selected_state/code.html)
- [D03.04D · internal import result](design-reference/stitch_hms_design_system_shell/d03.04d_internal_import_result/code.html)
- [D03.05 · internal review](design-reference/stitch_hms_design_system_shell/d03.05_internal_review/code.html)
- [D03.06 · internal upload](design-reference/stitch_hms_design_system_shell/d03.06_internal_upload/code.html)
- [D03.07 · internal finish](design-reference/stitch_hms_design_system_shell/d03.07_internal_finish/code.html)

</details>

<details>
<summary>D04 · Instan (3)</summary>

- [D04.01 · instan input default](design-reference/stitch_hms_design_system_shell/d04.01_instan_input_default/code.html)
- [D04.02 · instan registered vendor](design-reference/stitch_hms_design_system_shell/d04.02_instan_registered_vendor/code.html)
- [D04.03 · instan other vendor](design-reference/stitch_hms_design_system_shell/d04.03_instan_other_vendor/code.html)

</details>

<details>
<summary>D05 · Eksternal (7)</summary>

- [D05.01 · eksternal method selection](design-reference/stitch_hms_design_system_shell/d05.01_eksternal_method_selection/code.html)
- [D05.02 · eksternal input SPK](design-reference/stitch_hms_design_system_shell/d05.02_eksternal_input_spk/code.html)
- [D05.03A · eksternal import manifest button](design-reference/stitch_hms_design_system_shell/d05.03a_eksternal_import_manifest_button/code.html)
- [D05.03B · eksternal upload manifest modal](design-reference/stitch_hms_design_system_shell/d05.03b_eksternal_upload_manifest_modal/code.html)
- [D05.03C · eksternal manifest selected state](design-reference/stitch_hms_design_system_shell/d05.03c_eksternal_manifest_selected_state/code.html)
- [D05.03D · eksternal import result](design-reference/stitch_hms_design_system_shell/d05.03d_eksternal_import_result/code.html)
- [D05.04 · eksternal other vendor](design-reference/stitch_hms_design_system_shell/d05.04_eksternal_other_vendor/code.html)

</details>

<details>
<summary>D06 · Review, unggah, dan penyelesaian (14)</summary>

- [D06.01 · internal review](design-reference/stitch_hms_design_system_shell/d06.01_internal_review/code.html)
- [D06.02 · instan review](design-reference/stitch_hms_design_system_shell/d06.02_instan_review/code.html)
- [D06.03 · eksternal review](design-reference/stitch_hms_design_system_shell/d06.03_eksternal_review/code.html)
- [D06.04 · review with duplicate documents](design-reference/stitch_hms_design_system_shell/d06.04_review_with_duplicate_documents/code.html)
- [D06.05 · review with invalid documents](design-reference/stitch_hms_design_system_shell/d06.05_review_with_invalid_documents/code.html)
- [D06.06 · evidence preview](design-reference/stitch_hms_design_system_shell/d06.06_evidence_preview/code.html)
- [D06.07 · upload progress modal](design-reference/stitch_hms_design_system_shell/d06.07_upload_progress_modal/code.html)
- [D06.08 · upload failed recovery](design-reference/stitch_hms_design_system_shell/d06.08_upload_failed_recovery/code.html)
- [D06.09 · upload verified](design-reference/stitch_hms_design_system_shell/d06.09_upload_verified/code.html)
- [D06.10 · finish success](design-reference/stitch_hms_design_system_shell/d06.10_finish_success/code.html)
- [D06.11 · finish with WhatsApp pending](design-reference/stitch_hms_design_system_shell/d06.11_finish_with_whatsapp_pending/code.html)
- [D06.12 · finish with WhatsApp failed](design-reference/stitch_hms_design_system_shell/d06.12_finish_with_whatsapp_failed/code.html)
- [D06.13 · communication center reply email](design-reference/stitch_hms_design_system_shell/d06.13_communication_center_reply_email/code.html)
- [D06.14 · finish unconfirmed recovery](design-reference/stitch_hms_design_system_shell/d06.14_finish_unconfirmed_recovery/code.html)

</details>

<details>
<summary>D07 · POD History (17)</summary>

- [D07.01 · POD history default](design-reference/stitch_hms_design_system_shell/d07.01_pod_history_default/code.html)
- [D07.02 · filter panel expanded](design-reference/stitch_hms_design_system_shell/d07.02_filter_panel_expanded/code.html)
- [D07.03 · filter panel collapsed](design-reference/stitch_hms_design_system_shell/d07.03_filter_panel_collapsed/code.html)
- [D07.04 · batch search modal](design-reference/stitch_hms_design_system_shell/d07.04_batch_search_modal/code.html)
- [D07.05 · import Excel modal](design-reference/stitch_hms_design_system_shell/d07.05_import_excel_modal/code.html)
- [D07.06 · filtered search results](design-reference/stitch_hms_design_system_shell/d07.06_filtered_search_results/code.html)
- [D07.07 · no results](design-reference/stitch_hms_design_system_shell/d07.07_no_results/code.html)
- [D07.08 · POD detail drawer](design-reference/stitch_hms_design_system_shell/d07.08_pod_detail_drawer/code.html)
- [D07.09 · dokumen tab](design-reference/stitch_hms_design_system_shell/d07.09_dokumen_tab/code.html)
- [D07.10 · evidence gallery](design-reference/stitch_hms_design_system_shell/d07.10_evidence_gallery/code.html)
- [D07.11 · full size evidence preview](design-reference/stitch_hms_design_system_shell/d07.11_full_size_evidence_preview/code.html)
- [D07.12 · WhatsApp history](design-reference/stitch_hms_design_system_shell/d07.12_whatsapp_history/code.html)
- [D07.13 · reply email history](design-reference/stitch_hms_design_system_shell/d07.13_reply_email_history/code.html)
- [D07.14 · WhatsApp failed state](design-reference/stitch_hms_design_system_shell/d07.14_whatsapp_failed_state/code.html)
- [D07.15 · legacy read only detail](design-reference/stitch_hms_design_system_shell/d07.15_legacy_read_only_detail/code.html)
- [D07.16 · loading and error states](design-reference/stitch_hms_design_system_shell/d07.16_loading_and_error_states/code.html)
- [D07.17 · mobile responsive layout](design-reference/stitch_hms_design_system_shell/d07.17_mobile_responsive_layout/code.html)

</details>

<details>
<summary>D08 · Pengaturan (16)</summary>

- [D08.01 · central configuration overview](design-reference/stitch_hms_design_system_shell/d08.01_central_configuration_overview/code.html)
- [D08.02 · general](design-reference/stitch_hms_design_system_shell/d08.02_general/code.html)
- [D08.03 · workflow](design-reference/stitch_hms_design_system_shell/d08.03_workflow/code.html)
- [D08.04 · upload evidence](design-reference/stitch_hms_design_system_shell/d08.04_upload_evidence/code.html)
- [D08.05 · document rules](design-reference/stitch_hms_design_system_shell/d08.05_document_rules/code.html)
- [D08.06 · master vendor](design-reference/stitch_hms_design_system_shell/d08.06_master_vendor/code.html)
- [D08.07 · add vendor](design-reference/stitch_hms_design_system_shell/d08.07_add_vendor/code.html)
- [D08.08 · WhatsApp configuration](design-reference/stitch_hms_design_system_shell/d08.08_whatsapp_configuration/code.html)
- [D08.09 · protected database storage](design-reference/stitch_hms_design_system_shell/d08.09_protected_database_storage/code.html)
- [D08.10 · unsaved changes](design-reference/stitch_hms_design_system_shell/d08.10_unsaved_changes/code.html)
- [D08.11 · confirm save](design-reference/stitch_hms_design_system_shell/d08.11_confirm_save/code.html)
- [D08.12 · save success](design-reference/stitch_hms_design_system_shell/d08.12_save_success/code.html)
- [D08.13 · validation error](design-reference/stitch_hms_design_system_shell/d08.13_validation_error/code.html)
- [D08.14 · stale configuration](design-reference/stitch_hms_design_system_shell/d08.14_stale_configuration/code.html)
- [D08.15 · production read only](design-reference/stitch_hms_design_system_shell/d08.15_production_read_only/code.html)
- [D08.16 · mobile responsive settings](design-reference/stitch_hms_design_system_shell/d08.16_mobile_responsive_settings/code.html)

</details>

<details>
<summary>D09 · Template (17)</summary>

- [D09.01 · smart template editor overview](design-reference/stitch_hms_design_system_shell/d09.01_smart_template_editor_overview/code.html)
- [D09.02 · internal template](design-reference/stitch_hms_design_system_shell/d09.02_internal_template/code.html)
- [D09.03 · instan template](design-reference/stitch_hms_design_system_shell/d09.03_instan_template/code.html)
- [D09.04 · eksternal SPK template](design-reference/stitch_hms_design_system_shell/d09.04_eksternal_spk_template/code.html)
- [D09.05 · eksternal manifest template](design-reference/stitch_hms_design_system_shell/d09.05_eksternal_manifest_template/code.html)
- [D09.06 · variable library](design-reference/stitch_hms_design_system_shell/d09.06_variable_library/code.html)
- [D09.07 · WhatsApp live preview](design-reference/stitch_hms_design_system_shell/d09.07_whatsapp_live_preview/code.html)
- [D09.08 · reply email preview](design-reference/stitch_hms_design_system_shell/d09.08_reply_email_preview/code.html)
- [D09.09 · include email enabled](design-reference/stitch_hms_design_system_shell/d09.09_include_email_enabled/code.html)
- [D09.10 · include email disabled](design-reference/stitch_hms_design_system_shell/d09.10_include_email_disabled/code.html)
- [D09.11 · invalid template](design-reference/stitch_hms_design_system_shell/d09.11_invalid_template/code.html)
- [D09.12 · unsaved changes](design-reference/stitch_hms_design_system_shell/d09.12_unsaved_changes/code.html)
- [D09.13 · save confirmation](design-reference/stitch_hms_design_system_shell/d09.13_save_confirmation/code.html)
- [D09.14 · save success](design-reference/stitch_hms_design_system_shell/d09.14_save_success/code.html)
- [D09.15 · stale configuration](design-reference/stitch_hms_design_system_shell/d09.15_stale_configuration/code.html)
- [D09.16 · production read only](design-reference/stitch_hms_design_system_shell/d09.16_production_read_only/code.html)
- [D09.17 · mobile responsive editor](design-reference/stitch_hms_design_system_shell/d09.17_mobile_responsive_editor/code.html)

</details>

<details>
<summary>D10 · Tim dan peran (20)</summary>

- [D10.01 · master team default](design-reference/stitch_hms_design_system_shell/d10.01_master_team_default/code.html)
- [D10.02 · filtered user list](design-reference/stitch_hms_design_system_shell/d10.02_filtered_user_list/code.html)
- [D10.03 · tambah user modal](design-reference/stitch_hms_design_system_shell/d10.03_tambah_user_modal/code.html)
- [D10.04 · edit user drawer](design-reference/stitch_hms_design_system_shell/d10.04_edit_user_drawer/code.html)
- [D10.05 · nonaktifkan user confirmation](design-reference/stitch_hms_design_system_shell/d10.05_nonaktifkan_user_confirmation/code.html)
- [D10.06 · protected owner](design-reference/stitch_hms_design_system_shell/d10.06_protected_owner/code.html)
- [D10.07 · role management](design-reference/stitch_hms_design_system_shell/d10.07_role_management/code.html)
- [D10.08 · tambah role](design-reference/stitch_hms_design_system_shell/d10.08_tambah_role/code.html)
- [D10.09 · permission matrix](design-reference/stitch_hms_design_system_shell/d10.09_permission_matrix/code.html)
- [D10.10 · individual permission override](design-reference/stitch_hms_design_system_shell/d10.10_individual_permission_override/code.html)
- [D10.11 · effective permission](design-reference/stitch_hms_design_system_shell/d10.11_effective_permission/code.html)
- [D10.12 · bulk import modal](design-reference/stitch_hms_design_system_shell/d10.12_bulk_import_modal/code.html)
- [D10.13 · bulk import review](design-reference/stitch_hms_design_system_shell/d10.13_bulk_import_review/code.html)
- [D10.14 · import validation error](design-reference/stitch_hms_design_system_shell/d10.14_import_validation_error/code.html)
- [D10.15 · unsaved changes](design-reference/stitch_hms_design_system_shell/d10.15_unsaved_changes/code.html)
- [D10.16 · save confirmation](design-reference/stitch_hms_design_system_shell/d10.16_save_confirmation/code.html)
- [D10.17 · save success](design-reference/stitch_hms_design_system_shell/d10.17_save_success/code.html)
- [D10.18 · stale configuration](design-reference/stitch_hms_design_system_shell/d10.18_stale_configuration/code.html)
- [D10.19 · production read only](design-reference/stitch_hms_design_system_shell/d10.19_production_read_only/code.html)
- [D10.20 · mobile responsive layout](design-reference/stitch_hms_design_system_shell/d10.20_mobile_responsive_layout/code.html)

</details>

<details>
<summary>D11 · Audit Trail (14)</summary>

- [D11.01 · audit trail default](design-reference/stitch_hms_design_system_shell/d11.01_audit_trail_default/code.html)
- [D11.02 · aktivitas audit](design-reference/stitch_hms_design_system_shell/d11.02_aktivitas_audit/code.html)
- [D11.03 · WhatsApp audit](design-reference/stitch_hms_design_system_shell/d11.03_whatsapp_audit/code.html)
- [D11.04 · pengaturan audit](design-reference/stitch_hms_design_system_shell/d11.04_pengaturan_audit/code.html)
- [D11.05 · template audit](design-reference/stitch_hms_design_system_shell/d11.05_template_audit/code.html)
- [D11.06 · filter panel](design-reference/stitch_hms_design_system_shell/d11.06_filter_panel/code.html)
- [D11.07 · detail audit drawer](design-reference/stitch_hms_design_system_shell/d11.07_detail_audit_drawer/code.html)
- [D11.08 · before after configuration](design-reference/stitch_hms_design_system_shell/d11.08_before_after_configuration/code.html)
- [D11.09 · before after template](design-reference/stitch_hms_design_system_shell/d11.09_before_after_template/code.html)
- [D11.10 · WhatsApp failure detail](design-reference/stitch_hms_design_system_shell/d11.10_whatsapp_failure_detail/code.html)
- [D11.11 · empty state](design-reference/stitch_hms_design_system_shell/d11.11_empty_state/code.html)
- [D11.12 · loading error state](design-reference/stitch_hms_design_system_shell/d11.12_loading_error_state/code.html)
- [D11.13 · protected sensitive information](design-reference/stitch_hms_design_system_shell/d11.13_protected_sensitive_information/code.html)
- [D11.14 · mobile responsive layout](design-reference/stitch_hms_design_system_shell/d11.14_mobile_responsive_layout/code.html)

</details>
