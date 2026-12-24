# Pursership — Official Claude Code & OpenAI Codex Plugin

**Pursership Ship Agency OS** için tek paket halinde **Claude Code** ve **OpenAI Codex / ChatGPT** eklentisi.
Bu paket, Pursership'in **75 araçlık tam kapsamlı MCP sunucusunu** (`https://api.pursership.com/api/mcp`) OAuth 2.1 otomatik yetkilendirme ve denizcilik operasyon yetenekleriyle (Skills + Slash Commands) birlikte sunar.

---

## Paket İçeriği

```text
pursership-plugin/
├── .claude-plugin/
│   ├── plugin.json              # Anthropic Claude Code eklenti manifesti
│   └── marketplace.json         # Claude Code Marketplace kataloğu
├── .codex-plugin/
│   └── plugin.json              # OpenAI Codex / ChatGPT eklenti manifesti
├── .agents/
│   └── plugins/
│       └── marketplace.json     # OpenAI Codex Marketplace kataloğu
├── .mcp.json                    # Streamable HTTP MCP (https://api.pursership.com/api/mcp)
├── skills/pursership/SKILL.md   # Tüm Pursership modülleri için operasyon kılavuzu
└── commands/
    ├── daily-ops.md             # /pursership:daily-ops
    ├── voyage-brief.md          # /pursership:voyage-brief
    └── closing-check.md         # /pursership:closing-check
```

---

## 1. Kullanıcılar İçin Kurulum (Hemen Çalışır)

### Claude Code'da Kurulum
Claude Code içinde şu iki komutu çalıştırın:
   ```bash
   /plugin marketplace add furkanakturk1-eng/pursership-plugin
   /plugin install pursership@pursership
   ```
İlk Pursership komutu çalıştığında tarayıcı otomatik olarak `https://pursership.com/mcp/authorize` sayfasını açar; kullanıcı **İzin Ver**'e tıkladığında OAuth 2.1 bağlantısı kalıcı olarak tamamlanır.

### OpenAI Codex'te Kurulum
```bash
codex plugin marketplace add furkanakturk1-eng/pursership-plugin
codex plugin add pursership@pursership
```
Alternatif olarak yalnızca MCP bağlantısı için:
```bash
codex mcp add pursership --url https://api.pursership.com/api/mcp
codex mcp login pursership
```

---

## 2. Veri Erişimi ve Gizlilik / Data access & privacy

- Eklentide yerel kod, hook veya betik yoktur; yalnızca bir uzak MCP adresi, bir skill ve üç komut içerir.
- Tüm istekler yalnızca `https://api.pursership.com` adresine gider. Bağlantı OAuth 2.1 (PKCE) ile, kendi Pursership hesabınıza verdiğiniz izinle kurulur.
- Araçlar hesabınızın kayıtlarını okur ve değiştirir (sefer, gemi, mürettebat, kişi, PDA, mail vb.), silebilir ve e-posta gönderebilir. Okunan veriler kullandığınız yapay zekâ sağlayıcısına iletilir.
- Gizlilik politikası: https://pursership.com/privacy/

*The plugin ships no local code. It connects only to `https://api.pursership.com` over OAuth 2.1 with PKCE. Its tools can read, change and delete records in your Pursership account and send email; data they return is processed by your AI provider.*

---

## 3. Kapsanan Pursership Modülleri (Tam ERP MCP Kapsamı)

| Modül | Araçlar |
| --- | --- |
| **Ana Pano & Kapanış** | `get_dashboard_summary`, `get_voyage_closing_checklist` |
| **Seferler** | `list_voyages`, `get_voyage_details`, `create_voyage`, `update_voyage`, `delete_voyage` |
| **Port Log / SOF** | `list_port_logs`, `add_port_log`, `update_port_log`, `delete_port_log` |
| **Bunker, Draft & PSC** | `get_bunker_draft`, `update_bunker_draft` |
| **Kargo / BL** | `list_bl_items`, `create_bl_item`, `update_bl_item`, `delete_bl_item` |
| **Mürettebat Değişimi** | `list_crew_changes`, `create_crew_change`, `update_crew_change`, `delete_crew_change` |
| **Ziyaretçiler & Firmalar** | `list_visitors`, `create_visitor_firm`, `create_visitor`, `update_visitor`, `delete_visitor` |
| **Parça / Kargo** | `list_parcels`, `create_parcel`, `update_parcel`, `delete_parcel` |
| **Dilekçeler** | `list_petitions`, `create_petition`, `update_petition_status` |
| **Ön Varış & AI Önerileri** | `get_pre_arrival_status`, `mark_pre_arrival_doc_received`, `list_ai_extractions` |
| **PDA (Proforma Masraf)** | `list_pda_items`, `add_pda_item`, `update_pda_item`, `delete_pda_item` |
| **Master's Declaration** | `get_master_declaration` |
| **Filo, IACS & Yaptırım** | `list_ships`, `get_ship_details`, `create_ship`, `update_ship`, `search_iacs_registry`, `run_sanctions_check` |
| **Kurumlar & Notlar** | `list_companies`, `get_company_details`, `create_company`, `update_company`, `add_company_note` |
| **Kişiler** | `list_people`, `create_person`, `update_person` |
| **Mail Grupları & Mail Merkezi** | `list_mail_groups`, `create_mail_group`, `link_mail_group_to_voyage`, `list_emails`, `read_email`, `send_email`, `list_mail_templates` |
| **Görevler, Notlar & Hatırlatıcılar** | `list_tasks`, `create_task`, `update_task`, `update_task_status`, `list_task_templates`, `add_voyage_note`, `create_reminder`, `acknowledge_reminder` |
| **Ekip, Sohbet, Bildirim & Log** | `list_team_users`, `list_chat_conversations`, `send_team_message`, `list_notifications`, `list_recent_activity` |
