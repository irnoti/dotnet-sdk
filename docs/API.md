# all services: API reference

Generated from the irnoti API reference. Every call is a thin wrapper over one HTTP endpoint (`https://api.irnoti.com/v1` + path). *Scope* is the API-key scope the call needs; *sandbox* means an `irn_test_…` key works.

## sms

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.Sms.SosAsync(new { … })` | `POST /sms/sos` | `sms.send` | — | ارسال تضمین‌شده (SOS) |
| `irnoti.Sms.SendAsync(new { … })` | `POST /sms/send` | `sms.send` | yes | ارسال پیامک |
| `irnoti.Sms.QuoteAsync(new { … })` | `POST /sms/quote` | `sms.read` | yes | برآورد هزینه |
| `irnoti.Sms.PatternAsync(new { … })` | `POST /sms/pattern` | `sms.send` | yes | ارسال پترن (قالب) |
| `irnoti.Sms.ListMessagesAsync(new { … })` | `GET /sms/messages` | `sms.read` | yes | فهرست پیام‌ها |
| `irnoti.Sms.GetMessageAsync("id")` | `GET /sms/messages/{id}` | `sms.read` | yes | جزئیات یک پیام |
| `irnoti.Sms.ListLinesAsync()` | `GET /sms/lines` | `sms.read` | — | خطوط من |
| `irnoti.Sms.ScheduledAsync()` | `GET /sms/scheduled` | `sms.read` | — | ارسال‌های زمان‌بندی‌شده و تدریجی |
| `irnoti.Sms.CancelBatchAsync("id")` | `POST /sms/batches/{id}/cancel` | `sms.send` | — | لغو دستهٔ زمان‌بندی‌شده |
| `irnoti.Sms.BatchPauseAsync("id")` | `POST /sms/batches/{id}/pause` | `sms.send` | — | توقف ارسال تدریجی |
| `irnoti.Sms.BatchResumeAsync("id")` | `POST /sms/batches/{id}/resume` | `sms.send` | — | ادامهٔ ارسال تدریجی |
| `irnoti.Sms.CheckAsync("id")` | `POST /sms/messages/{id}/check` | `sms.read` | — | استعلام فوری وضعیت تحویل |

## phonebook

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.Phonebook.ListGroupsAsync()` | `GET /phonebook/groups` | `phonebook.read` | — | گروه‌های دفترچه تلفن |
| `irnoti.Phonebook.CreateGroupAsync(new { … })` | `POST /phonebook/groups` | `phonebook.write` | — | ساخت گروه |
| `irnoti.Phonebook.AddContactsAsync("id", new { … })` | `POST /phonebook/groups/{id}/contacts` | `phonebook.write` | — | افزودن مخاطب |
| `irnoti.Phonebook.GetGroupAsync("id")` | `GET /phonebook/groups/{id}` | `phonebook.read` | — | جزئیات گروه |
| `irnoti.Phonebook.UpdateGroupAsync("id", new { … })` | `PATCH /phonebook/groups/{id}` | `phonebook.write` | — | ویرایش گروه |
| `irnoti.Phonebook.DeleteGroupAsync("id")` | `DELETE /phonebook/groups/{id}` | `phonebook.write` | — | حذف گروه |
| `irnoti.Phonebook.ListGroupContactsAsync("id", new { … })` | `GET /phonebook/groups/{id}/contacts` | `phonebook.read` | — | مخاطبین یک گروه |
| `irnoti.Phonebook.ImportContactsAsync("id", new { … })` | `POST /phonebook/groups/{id}/import` | `phonebook.write` | — | درون‌ریزی مخاطب از فایل |
| `irnoti.Phonebook.AddGroupMembersAsync("id", new { … })` | `POST /phonebook/groups/{id}/members` | `phonebook.write` | — | افزودن مخاطب موجود به گروه |
| `irnoti.Phonebook.RemoveGroupMemberAsync("id", "contactId")` | `DELETE /phonebook/groups/{id}/contacts/{contactId}` | `phonebook.write` | — | خروج یک مخاطب از گروه |
| `irnoti.Phonebook.RemoveGroupMembersAsync("id", new { … })` | `POST /phonebook/groups/{id}/members/remove` | `phonebook.write` | — | خروج چند مخاطب از گروه |
| `irnoti.Phonebook.ListContactsAsync(new { … })` | `GET /phonebook/contacts` | `phonebook.read` | — | همهٔ مخاطبان |
| `irnoti.Phonebook.CreateContactAsync(new { … })` | `POST /phonebook/contacts` | `phonebook.write` | — | ساخت مخاطب |
| `irnoti.Phonebook.DeleteContactsAsync(new { … })` | `POST /phonebook/contacts/delete` | `phonebook.write` | — | حذف گروهی مخاطبان |
| `irnoti.Phonebook.UpdateContactAsync("id", new { … })` | `PATCH /phonebook/contacts/{id}` | `phonebook.write` | — | ویرایش مخاطب |
| `irnoti.Phonebook.DeleteContactAsync("id")` | `DELETE /phonebook/contacts/{id}` | `phonebook.write` | — | حذف مخاطب |

## broker

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.Broker.ListAsync()` | `GET /broker/bots` | `broker.read` | — | فهرست سرویس‌ها |
| `irnoti.Broker.GetAsync("id")` | `GET /broker/bots/{id}` | `broker.read` | — | مشاهدهٔ یک ربات |
| `irnoti.Broker.CreateAsync(new { … })` | `POST /broker/bots` | `broker.write` | — | ثبت سرویس |
| `irnoti.Broker.RenameAsync("id", new { … })` | `PATCH /broker/bots/{id}` | `broker.write` | — | ویرایش نام |
| `irnoti.Broker.ReplaceTokenAsync("id", new { … })` | `PUT /broker/bots/{id}/token` | `broker.write` | — | تعویض توکن |
| `irnoti.Broker.RotateAsync("id")` | `POST /broker/bots/{id}/rotate` | `broker.write` | — | لینک جدید |
| `irnoti.Broker.DeleteAsync("id")` | `DELETE /broker/bots/{id}` | `broker.write` | — | حذف ربات |
| `irnoti.Broker.RequestAsync("id", new { … })` | `POST /broker/bots/{id}/request` | `broker.request` | — | ارسال درخواست به تلگرام |
| `irnoti.Broker.GetUpdatesAsync("id", new { … })` | `POST /broker/bots/{id}/updates` | `broker.request` | — | دریافت درخواست‌ها (Polling) |
| `irnoti.Broker.GetWebhookAsync("id")` | `GET /broker/bots/{id}/webhook` | `broker.read` | — | وضعیت وب‌هوک |
| `irnoti.Broker.SetWebhookAsync("id", new { … })` | `PUT /broker/bots/{id}/webhook` | `broker.write` | — | تنظیم آدرس بازگشتی (وب‌هوک) |
| `irnoti.Broker.DeleteWebhookAsync("id")` | `DELETE /broker/bots/{id}/webhook` | `broker.write` | — | حذف وب‌هوک |
| `irnoti.Broker.MoveAsync("id", new { … })` | `POST /broker/bots/{id}/move` | `broker.write` | — | انتقال ربات به پروژه |

## wallet

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.Wallet.GetAsync()` | `GET /wallet` | `wallet.read` | — | اعتبار |
| `irnoti.Wallet.TransactionsAsync(new { … })` | `GET /wallet/transactions` | `wallet.read` | — | تراکنش‌های کیف پول |

## email

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.Email.SendAsync(new { … })` | `POST /email/send` | `email.send` | — | ارسال ایمیل |
| `irnoti.Email.GetStatusAsync("id")` | `GET /email/outbound/{id}` | `email.read` | — | وضعیت و رویدادهای یک ایمیل |
| `irnoti.Email.ListOutboundAsync(new { … })` | `GET /email/outbound` | `email.read` | — | فهرست ایمیل‌های ارسالی |
| `irnoti.Email.CancelAsync("id")` | `POST /email/outbound/{id}/cancel` | `email.send` | — | لغو ایمیل زمان‌بندی‌شده |
| `irnoti.Email.OtpAsync(new { … })` | `GET /email/otp` | `email.read` | — | آخرین کدهای تأیید در صندوق |
| `irnoti.Email.OtpWaitAsync(new { … })` | `GET /email/otp/wait` | `email.read` | — | انتظار برای کد تأیید جدید |
| `irnoti.Email.ListMessagesAsync(new { … })` | `GET /email/messages` | `email.read` | — | فهرست نامه‌های دریافتی |
| `irnoti.Email.GetMessageAsync("id", new { … })` | `GET /email/messages/{id}` | `email.read` | — | خواندن یک نامه |
| `irnoti.Email.MessageActionsAsync(new { … })` | `POST /email/messages/actions` | `email.manage` | — | عملیات روی نامه‌ها |
| `irnoti.Email.ListDomainsAsync()` | `GET /email/domains` | `email.read` | — | فهرست دامنه‌ها |
| `irnoti.Email.AddDomainAsync(new { … })` | `POST /email/domains` | `email.manage` | — | افزودن دامنه |
| `irnoti.Email.CheckDomainAsync("id")` | `POST /email/domains/{id}/check` | `email.manage` | — | بررسی رکوردهای DNS |
| `irnoti.Email.CreateMailboxAsync(new { … })` | `POST /email/mailboxes` | `email.manage` | — | ساخت صندوق سازمانی |
| `irnoti.Email.PutTemplateAsync(new { … })` | `PUT /email/templates` | `email.manage` | — | ساخت یا بروزرسانی قالب |
| `irnoti.Email.AddSuppressionAsync(new { … })` | `POST /email/suppressions` | `email.manage` | — | افزودن به فهرست ممنوعه |
| `irnoti.Email.MeAsync()` | `GET /email/me` | `email.read` | — | وضعیت اشتراک و مصرف ایمیل |
| `irnoti.Email.InfoAsync()` | `GET /email/info` | `email.read` | — | نشانی SMTP و رویدادهای وب‌هوک |
| `irnoti.Email.ReportAsync(new { … })` | `GET /email/report` | `email.read` | — | گزارش مصرف و کیفیت ارسال |
| `irnoti.Email.OutboundCsvAsync(new { … })` | `GET /email/outbound.csv` | `email.read` | — | خروجی CSV ارسال‌ها |
| `irnoti.Email.CountsAsync(new { … })` | `GET /email/counts` | `email.read` | — | تعداد خوانده‌نشده‌ها |
| `irnoti.Email.ThreadAsync("threadId")` | `GET /email/threads/{threadId}` | `email.read` | — | رشتهٔ گفتگو |
| `irnoti.Email.CheckAsync(new { … })` | `POST /email/check` | `email.send` | — | اسپم‌سنج پیش از ارسال |
| `irnoti.Email.CheckSenderAsync("id")` | `POST /email/messages/{id}/check-sender` | `email.read` | — | بررسی اصالت فرستنده |
| `irnoti.Email.SaveDraftAsync(new { … })` | `POST /email/drafts` | `email.manage` | — | ذخیرهٔ پیش‌نویس |
| `irnoti.Email.EmptyFolderAsync(new { … })` | `POST /email/messages/empty` | `email.manage` | — | خالی‌کردن سطل زباله یا هرزنامه |
| `irnoti.Email.SyncAsync(new { … })` | `POST /email/sync` | `email.read` | — | همگام‌سازی فوری صندوق |
| `irnoti.Email.ListMailboxesAsync()` | `GET /email/mailboxes` | `email.read` | — | فهرست صندوق‌ها |
| `irnoti.Email.MailboxSettingsAsync("id")` | `GET /email/mailboxes/{id}/settings` | `email.read` | — | تنظیمات اتصال نرم‌افزار ایمیل |
| `irnoti.Email.UpdateMailboxAsync("id", new { … })` | `PATCH /email/mailboxes/{id}` | `email.manage` | — | ویرایش صندوق |
| `irnoti.Email.ResetMailboxPasswordAsync("id", new { … })` | `POST /email/mailboxes/{id}/password` | `email.manage` | — | رمز جدید صندوق |
| `irnoti.Email.DeleteMailboxAsync("id")` | `DELETE /email/mailboxes/{id}` | `email.manage` | — | حذف صندوق |
| `irnoti.Email.GetDomainAsync("id")` | `GET /email/domains/{id}` | `email.read` | — | جزئیات دامنه و رکوردهای DNS |
| `irnoti.Email.SetCatchAllAsync("id", new { … })` | `PUT /email/domains/{id}/catch-all` | `email.manage` | — | تنظیم Catch-all |
| `irnoti.Email.DeleteDomainAsync("id")` | `DELETE /email/domains/{id}` | `email.manage` | — | حذف دامنه |
| `irnoti.Email.ListAliasesAsync("id")` | `GET /email/domains/{id}/aliases` | `email.read` | — | فهرست نام‌های مستعار |
| `irnoti.Email.AddAliasAsync("id", new { … })` | `POST /email/domains/{id}/aliases` | `email.manage` | — | افزودن نام مستعار |
| `irnoti.Email.UpdateAliasAsync("id", new { … })` | `PATCH /email/aliases/{id}` | `email.manage` | — | ویرایش مقصدهای نام مستعار |
| `irnoti.Email.DeleteAliasAsync("id")` | `DELETE /email/aliases/{id}` | `email.manage` | — | حذف نام مستعار |
| `irnoti.Email.ListContactsAsync(new { … })` | `GET /email/contacts` | `email.read` | — | فهرست مخاطبین |
| `irnoti.Email.AddContactAsync(new { … })` | `POST /email/contacts` | `email.manage` | — | افزودن مخاطب |
| `irnoti.Email.UpdateContactAsync("id", new { … })` | `PATCH /email/contacts/{id}` | `email.manage` | — | ویرایش مخاطب |
| `irnoti.Email.DeleteContactAsync("id")` | `DELETE /email/contacts/{id}` | `email.manage` | — | حذف مخاطب |
| `irnoti.Email.ContactsCsvAsync()` | `GET /email/contacts.csv` | `email.read` | — | خروجی CSV مخاطبین |
| `irnoti.Email.ImportContactsCsvAsync(new { … })` | `POST /email/contacts/import/csv` | `email.manage` | — | ورود مخاطبین از CSV |
| `irnoti.Email.ImportContactsVcardAsync(new { … })` | `POST /email/contacts/import/vcard` | `email.manage` | — | ورود مخاطبین از vCard |
| `irnoti.Email.ListLabelsAsync()` | `GET /email/labels` | `email.read` | — | فهرست برچسب‌ها |
| `irnoti.Email.AddLabelAsync(new { … })` | `POST /email/labels` | `email.manage` | — | ساخت برچسب |
| `irnoti.Email.UpdateLabelAsync("id", new { … })` | `PATCH /email/labels/{id}` | `email.manage` | — | ویرایش برچسب |
| `irnoti.Email.DeleteLabelAsync("id")` | `DELETE /email/labels/{id}` | `email.manage` | — | حذف برچسب |
| `irnoti.Email.ListRulesAsync()` | `GET /email/rules` | `email.read` | — | فهرست قوانین |
| `irnoti.Email.AddRuleAsync(new { … })` | `POST /email/rules` | `email.manage` | — | ساخت قانون |
| `irnoti.Email.UpdateRuleAsync("id", new { … })` | `PATCH /email/rules/{id}` | `email.manage` | — | ویرایش قانون |
| `irnoti.Email.DeleteRuleAsync("id")` | `DELETE /email/rules/{id}` | `email.manage` | — | حذف قانون |
| `irnoti.Email.ListTemplatesAsync()` | `GET /email/templates` | `email.read` | — | فهرست قالب‌ها |
| `irnoti.Email.DeleteTemplateAsync("id")` | `DELETE /email/templates/{id}` | `email.manage` | — | حذف قالب |
| `irnoti.Email.ListSuppressionsAsync()` | `GET /email/suppressions` | `email.read` | — | فهرست ممنوعه |
| `irnoti.Email.RemoveSuppressionAsync(new { … })` | `DELETE /email/suppressions` | `email.manage` | — | خارج‌کردن از فهرست ممنوعه |
| `irnoti.Email.ListOtpRelaysAsync()` | `GET /email/otp-relays` | `email.read` | — | فهرست بازارسال کد تأیید |
| `irnoti.Email.AddOtpRelayAsync(new { … })` | `POST /email/otp-relays` | `email.manage` | — | ساخت بازارسال کد تأیید |
| `irnoti.Email.VerifyOtpRelayAsync("id", new { … })` | `POST /email/otp-relays/{id}/verify` | `email.manage` | — | تأیید مقصد بازارسال |
| `irnoti.Email.ResendOtpRelayAsync("id")` | `POST /email/otp-relays/{id}/resend` | `email.manage` | — | ارسال دوباره کد تأیید مقصد |
| `irnoti.Email.TestOtpRelayAsync("id")` | `POST /email/otp-relays/{id}/test` | `email.manage` | — | ارسال آزمایشی |
| `irnoti.Email.ToggleOtpRelayAsync("id", new { … })` | `PATCH /email/otp-relays/{id}` | `email.manage` | — | روشن یا خاموش کردن بازارسال |
| `irnoti.Email.DeleteOtpRelayAsync("id")` | `DELETE /email/otp-relays/{id}` | `email.manage` | — | حذف بازارسال |
| `irnoti.Email.SenderIconAsync("domain")` | `GET /email/sender-icon/{domain}` | `email.read` | — | آیکن فرستنده |

## tts

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.Tts.SayGetAsync(new { … })` | `GET /tts/say` | `tts.say` | yes | تبدیل متن به گفتار (GET) |
| `irnoti.Tts.SayPostAsync(new { … })` | `POST /tts/say` | `tts.say` | yes | تبدیل متن به گفتار (POST) |
| `irnoti.Tts.InfoAsync()` | `GET /public/tts/info` | — | — | صداها، قالب‌ها و تعرفهٔ TTS |

## ai

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.Ai.ModelsAsync()` | `GET /ai/models` | `ai.read` | — | فهرست مدل‌های هوش مصنوعی |
| `irnoti.Ai.BalanceAsync()` | `GET /ai/balance` | `ai.read` | — | موجودی اعتبار هوش مصنوعی |
| `irnoti.Ai.ChatAsync(new { … })` | `POST /ai/chat/completions` | `ai.chat` | — | گفتگو با مدل (Chat Completions) |
| `irnoti.Ai.ImagesAsync(new { … })` | `POST /ai/images/generations` | `ai.image` | — | ساخت تصویر |
| `irnoti.Ai.EmbeddingsAsync(new { … })` | `POST /ai/embeddings` | `ai.embed` | — | بردار معنایی (Embedding) |
| `irnoti.Ai.ModerationsAsync(new { … })` | `POST /ai/moderations` | `ai.moderate` | — | پایش محتوا (Moderation) |
| `irnoti.Ai.TranscriptionsAsync(new { … })` | `POST /ai/audio/transcriptions` | `ai.stt` | — | تبدیل گفتار به متن |
| `irnoti.Ai.DecisionsAsync(new { … })` | `POST /ai/decisions` | `ai.decide` | — | تصمیم‌گیری (پرسش نوع‌دار) |
| `irnoti.Ai.RerankAsync(new { … })` | `POST /ai/rerank` | `ai.rerank` | — | مرتب‌سازی بر اساس ربط (Rerank) |
| `irnoti.Ai.AudioAsync(new { … })` | `POST /ai/audio/generations` | `ai.audio` | — | ساخت موسیقی و افکت صوتی |

## video

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.Video.ModelsAsync()` | `GET /video/models` | `video.read` | — | فهرست مدل‌های ویدئو |
| `irnoti.Video.CreateAsync(new { … })` | `POST /video/jobs` | `video.create` | — | ثبت درخواست ساخت ویدئو |
| `irnoti.Video.ListAsync(new { … })` | `GET /video/jobs` | `video.read` | — | فهرست ویدئوها |
| `irnoti.Video.GetAsync("id")` | `GET /video/jobs/{id}` | `video.read` | — | وضعیت یک ویدئو |
| `irnoti.Video.CancelAsync("id")` | `POST /video/jobs/{id}/cancel` | `video.create` | — | لغو ساخت ویدئو |
| `irnoti.Video.FileAsync("id")` | `GET /video/jobs/{id}/file` | `video.read` | — | دریافت فایل ویدئو |

## verify

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.Verify.InfoAsync()` | `GET /verify/info` | `verify.read` | — | قیمت هر تأیید |
| `irnoti.Verify.CreateAsync(new { … })` | `POST /verify/sessions` | `verify.send` | yes | شروع نشست تأیید |
| `irnoti.Verify.ListAsync(new { … })` | `GET /verify/sessions` | `verify.read` | — | فهرست نشست‌های تأیید |
| `irnoti.Verify.GetAsync("id")` | `GET /verify/sessions/{id}` | `verify.read` | — | وضعیت یک نشست |
| `irnoti.Verify.CancelAsync("id")` | `POST /verify/sessions/{id}/cancel` | `verify.send` | — | لغو نشست |
| `irnoti.Verify.StatsAsync()` | `GET /verify/stats` | `verify.read` | — | آمار تأیید |
| `irnoti.Verify.PublicInfoAsync("token")` | `GET /verify/{token}` | — | — | اطلاعات صفحهٔ تأیید |
| `irnoti.Verify.PublicConfirmAsync("token", new { … })` | `POST /verify/{token}/confirm` | — | — | تأیید نشست با کاربر |
| `irnoti.Verify.PublicResendAsync("token")` | `POST /verify/{token}/resend` | — | — | ارسال دوبارهٔ کد |

## services

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.Services.AvailabilityAsync()` | `GET /services/availability` | `sms.read` | — | سرویس‌های فعال |
| `irnoti.Services.PricesAsync()` | `GET /services/prices` | `sms.read` | — | تعرفهٔ سرویس‌ها |
| `irnoti.Services.IntlRatesAsync()` | `GET /services/international/rates` | `sms.read` | — | نرخ پیامک بین‌المللی |
| `irnoti.Services.VoicefilesAsync()` | `GET /services/voicefile/files` | `sms.read` | — | پیام‌های صوتی آماده |
| `irnoti.Services.SmartAppsAsync()` | `GET /services/smart/apps` | `sms.read` | — | اپ‌های اعلان برای ارسال هوشمند |
| `irnoti.Services.RouteAsync("product")` | `GET /services/{product}/route` | `sms.read` | — | خط ارسال سرویس |
| `irnoti.Services.AudienceAsync("product")` | `GET /services/{product}/audience` | `sms.read` | — | تعداد مخاطب موجود |
| `irnoti.Services.QuoteAsync("product", new { … })` | `POST /services/{product}/quote` | `sms.read` | — | برآورد قیمت سفارش |
| `irnoti.Services.CreateAsync("product", new { … })` | `POST /services/{product}` | `sms.send` | — | ثبت سفارش سرویس |
| `irnoti.Services.ListAsync("product")` | `GET /services/{product}` | `sms.read` | — | سفارش‌های یک سرویس |
| `irnoti.Services.GetAsync("product", "id")` | `GET /services/{product}/{id}` | `sms.read` | — | جزئیات سفارش |
| `irnoti.Services.RefreshAsync("product", "id")` | `POST /services/{product}/{id}/refresh` | `sms.read` | — | به‌روزرسانی وضعیت سفارش |
| `irnoti.Services.CancelAsync("product", "id")` | `POST /services/{product}/{id}/cancel` | `sms.send` | — | لغو سفارش |

## voip

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.Voip.PriceAsync()` | `GET /voip/price` | `sms.read` | — | تعرفهٔ تماس |
| `irnoti.Voip.CallAsync(new { … })` | `POST /voip/calls` | `sms.send` | — | برقراری تماس (Click-to-Call) |
| `irnoti.Voip.CallsAsync(new { … })` | `GET /voip/calls` | `sms.read` | — | تاریخچهٔ تماس‌ها |
| `irnoti.Voip.OtpAsync()` | `POST /voip/otp` | `sms.send` | — | کد تأیید صوتی |
| `irnoti.Voip.LiveAsync()` | `GET /voip/live` | `sms.read` | — | تماس‌های زنده |

## linkTracker

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.LinkTracker.SendAsync(new { … })` | `POST /link-tracker/send` | `sms.send` | — | ارسال با لینک کوتاه ردیابی‌شده |
| `irnoti.LinkTracker.HoldoutsAsync()` | `GET /link-tracker/holdouts` | `sms.read` | — | آزمون‌های در انتظار تصمیم |
| `irnoti.LinkTracker.HoldoutNowAsync("id")` | `POST /link-tracker/holdouts/{id}/send-now` | `sms.send` | — | تعیین فوری برندهٔ آزمون |
| `irnoti.LinkTracker.CampaignsAsync()` | `GET /link-tracker/campaigns` | `sms.read` | — | کمپین‌های لینک‌دار |
| `irnoti.LinkTracker.CampaignAsync("batchId")` | `GET /link-tracker/campaigns/{batchId}` | `sms.read` | — | گزارش کمپین لینک‌دار |

## numberBanks

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.NumberBanks.ListAsync()` | `GET /number-banks` | `sms.read` | — | فهرست بانک‌های شماره |
| `irnoti.NumberBanks.FacetsAsync("id")` | `GET /number-banks/{id}/facets` | `sms.read` | — | فیلترهای بانک |
| `irnoti.NumberBanks.QuoteAsync(new { … })` | `POST /number-banks/quote` | `sms.read` | — | برآورد هزینهٔ ارسال از بانک |
| `irnoti.NumberBanks.SendAsync(new { … })` | `POST /number-banks/send` | `sms.send` | — | ارسال به شماره‌های بانک |

## projectSms

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.ProjectSms.SendAsync(new { … })` | `POST /project-sms/send` | `project.sms.send` | — | ارسال پیامک پروژه |
| `irnoti.ProjectSms.PatternAsync(new { … })` | `POST /project-sms/pattern` | `project.sms.send` | — | ارسال پترن پروژه |
| `irnoti.ProjectSms.QuoteAsync(new { … })` | `POST /project-sms/quote` | `project.sms.read` | — | برآورد هزینهٔ پیامک پروژه |
| `irnoti.ProjectSms.MessagesAsync(new { … })` | `GET /project-sms/messages` | `project.sms.read` | — | پیام‌های پروژه |
| `irnoti.ProjectSms.UsageAsync(new { … })` | `GET /project-sms/usage` | `project.sms.read` | — | مصرف بستهٔ پروژه |

## bots

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.Bots.InfoAsync()` | `GET /botbuilder/info` | `bot.read` | — | اطلاعات ربات‌ساز |
| `irnoti.Bots.ListAsync(new { … })` | `GET /botbuilder/bots` | `bot.read` | — | فهرست ربات‌ها |
| `irnoti.Bots.GetAsync("id")` | `GET /botbuilder/bots/{id}` | `bot.read` | — | جزئیات ربات |
| `irnoti.Bots.CustomersAsync("id", new { … })` | `GET /botbuilder/bots/{id}/customers` | `bot.read` | — | مشتریان ربات |
| `irnoti.Bots.SubscribersAsync("id", new { … })` | `GET /botbuilder/bots/{id}/subscribers` | `bot.read` | — | مشترکین ربات |
| `irnoti.Bots.MessagesAsync("id", new { … })` | `GET /botbuilder/bots/{id}/messages` | `bot.read` | — | پیام‌های ارسالی ربات |
| `irnoti.Bots.StatsAsync("id")` | `GET /botbuilder/bots/{id}/stats` | `bot.read` | — | آمار ارسال ربات |
| `irnoti.Bots.ShopOrdersAsync("id", new { … })` | `GET /botbuilder/bots/{id}/shop/orders` | `bot.read` | — | سفارش‌های فروشگاه ربات |
| `irnoti.Bots.ShopStatsAsync("id")` | `GET /botbuilder/bots/{id}/shop/stats` | `bot.read` | — | آمار فروشگاه ربات |
| `irnoti.Bots.SendAsync("id", new { … })` | `POST /botbuilder/bots/{id}/send` | `bot.send` | — | ارسال پیام از ربات |
| `irnoti.Bots.OtpAsync("id", new { … })` | `POST /botbuilder/bots/{id}/otp` | `bot.send` | — | ارسال کد تأیید از ربات |

## push

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.Push.ListAppsAsync(new { … })` | `GET /sdk-apps` | `broker.read` | — | فهرست اپ‌های پوش |
| `irnoti.Push.GetAppAsync("id")` | `GET /sdk-apps/{id}` | `broker.read` | — | جزئیات اپ پوش |
| `irnoti.Push.CreateAppAsync(new { … })` | `POST /sdk-apps` | `broker.write` | — | ساخت اپ پوش |
| `irnoti.Push.UpdateAppAsync("id", new { … })` | `PATCH /sdk-apps/{id}` | `broker.write` | — | ویرایش اپ پوش |
| `irnoti.Push.AppCredentialAsync("id", new { … })` | `PUT /sdk-apps/{id}/credential` | `broker.write` | — | جایگزینی اعتبارنامهٔ Firebase |
| `irnoti.Push.RotateAppAsync("id")` | `POST /sdk-apps/{id}/rotate-key` | `broker.write` | — | چرخش کلید عمومی |
| `irnoti.Push.MoveAppAsync("id", new { … })` | `POST /sdk-apps/{id}/move` | `broker.write` | — | انتقال اپ به پروژه |
| `irnoti.Push.DeleteAppAsync("id")` | `DELETE /sdk-apps/{id}` | `broker.write` | — | حذف اپ پوش |
| `irnoti.Push.ListDevicesAsync("id", new { … })` | `GET /sdk-apps/{id}/devices` | `broker.read` | — | دستگاه‌های اپ |
| `irnoti.Push.DeviceAsync("id", "deviceId")` | `GET /sdk-apps/{id}/devices/{deviceId}` | `broker.read` | — | جزئیات دستگاه |
| `irnoti.Push.DeleteDeviceAsync("id", "deviceId")` | `DELETE /sdk-apps/{id}/devices/{deviceId}` | `broker.write` | — | حذف دستگاه |
| `irnoti.Push.ContactLookupAsync("id", new { … })` | `GET /sdk-apps/{id}/contacts` | `broker.write` | — | جست‌وجوی مخاطب برای اتصال |
| `irnoti.Push.DeviceLinkAsync("id", "deviceId", new { … })` | `PUT /sdk-apps/{id}/devices/{deviceId}/contact` | `broker.write` | — | اتصال دستگاه به مخاطب |
| `irnoti.Push.DeviceUnlinkAsync("id", "deviceId")` | `DELETE /sdk-apps/{id}/devices/{deviceId}/contact` | `broker.write` | — | جدا کردن دستگاه از مخاطب |
| `irnoti.Push.SendAsync("id", new { … })` | `POST /sdk-apps/{id}/send` | `broker.write` | — | ارسال پوش |
| `irnoti.Push.CancelMessageAsync("id", "messageId")` | `POST /sdk-apps/{id}/messages/{messageId}/cancel` | `broker.write` | — | لغو پوش زمان‌بندی‌شده |
| `irnoti.Push.ListMessagesAsync("id", new { … })` | `GET /sdk-apps/{id}/messages` | `broker.read` | — | پوش‌های ارسالی |
| `irnoti.Push.MessageStatsAsync("id", "messageId")` | `GET /sdk-apps/{id}/messages/{messageId}/stats` | `broker.read` | — | آمار یک پوش |
| `irnoti.Push.MessagesCsvAsync("id")` | `GET /sdk-apps/{id}/messages/export.csv` | `broker.read` | — | خروجی CSV پوش‌ها |
| `irnoti.Push.AnalyticsAsync("id", new { … })` | `GET /sdk-apps/{id}/analytics` | `broker.read` | — | تحلیل اپ |
| `irnoti.Push.InsightsAsync("id", new { … })` | `GET /sdk-apps/{id}/insights` | `broker.read` | — | بینش رفتار کاربران |
| `irnoti.Push.TransportsAsync("id")` | `GET /sdk-apps/{id}/transports` | `broker.read` | — | وضعیت کانال‌های ارسال |
| `irnoti.Push.SetApnsAsync("id", new { … })` | `PUT /sdk-apps/{id}/apns` | `broker.write` | — | تنظیم APNs مستقیم |
| `irnoti.Push.DeleteApnsAsync("id")` | `DELETE /sdk-apps/{id}/apns` | `broker.write` | — | حذف APNs |
| `irnoti.Push.SetWebpushAsync("id", new { … })` | `POST /sdk-apps/{id}/webpush` | `broker.write` | — | فعال‌سازی وب‌پوش |
| `irnoti.Push.DeleteWebpushAsync("id")` | `DELETE /sdk-apps/{id}/webpush` | `broker.write` | — | حذف وب‌پوش |
| `irnoti.Push.ListAutomationsAsync("id")` | `GET /sdk-apps/{id}/automations` | `broker.read` | — | اتوماسیون‌های پوش |
| `irnoti.Push.CreateAutomationAsync("id", new { … })` | `POST /sdk-apps/{id}/automations` | `broker.write` | — | ساخت اتوماسیون پوش |
| `irnoti.Push.UpdateAutomationAsync("id", "aid", new { … })` | `PATCH /sdk-apps/{id}/automations/{aid}` | `broker.write` | — | ویرایش اتوماسیون |
| `irnoti.Push.DeleteAutomationAsync("id", "aid")` | `DELETE /sdk-apps/{id}/automations/{aid}` | `broker.write` | — | حذف اتوماسیون |
| `irnoti.Push.AutomationRunsAsync("id", "aid")` | `GET /sdk-apps/{id}/automations/{aid}/runs` | `broker.read` | — | اجراهای اتوماسیون |
| `irnoti.Push.ListFormsAsync("id")` | `GET /sdk-apps/{id}/forms` | `broker.read` | — | فرم‌های اپ |
| `irnoti.Push.CreateFormAsync("id", new { … })` | `POST /sdk-apps/{id}/forms` | `broker.write` | — | ساخت فرم |
| `irnoti.Push.UpdateFormAsync("id", "fid", new { … })` | `PATCH /sdk-apps/{id}/forms/{fid}` | `broker.write` | — | ویرایش فرم |
| `irnoti.Push.DeleteFormAsync("id", "fid")` | `DELETE /sdk-apps/{id}/forms/{fid}` | `broker.write` | — | حذف فرم |
| `irnoti.Push.FormStatsAsync("id", "fid", new { … })` | `GET /sdk-apps/{id}/forms/{fid}/stats` | `broker.read` | — | آمار فرم |
| `irnoti.Push.ListFeedsAsync("id")` | `GET /sdk-apps/{id}/feeds` | `broker.read` | — | فیدهای خودکار |
| `irnoti.Push.CreateFeedAsync("id", new { … })` | `POST /sdk-apps/{id}/feeds` | `broker.write` | — | ساخت فید |
| `irnoti.Push.UpdateFeedAsync("id", "fid", new { … })` | `PATCH /sdk-apps/{id}/feeds/{fid}` | `broker.write` | — | ویرایش فید |
| `irnoti.Push.DeleteFeedAsync("id", "fid")` | `DELETE /sdk-apps/{id}/feeds/{fid}` | `broker.write` | — | حذف فید |
| `irnoti.Push.CheckFeedAsync("id", "fid")` | `POST /sdk-apps/{id}/feeds/{fid}/check` | `broker.write` | — | بررسی فوری فید |

## voipRouting

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.VoipRouting.ListRoutesAsync()` | `GET /voip/routes` | `sms.read` | — | مسیر تماس شماره‌ها |
| `irnoti.VoipRouting.PutRouteAsync("numberId", new { … })` | `PUT /voip/routes/{numberId}` | `sms.send` | — | تنظیم مسیر یک شماره |
| `irnoti.VoipRouting.DeleteRouteAsync("numberId")` | `DELETE /voip/routes/{numberId}` | `sms.send` | — | حذف مسیر شماره |
| `irnoti.VoipRouting.RoutePreviewAsync("numberId", new { … })` | `GET /voip/routes/{numberId}/preview` | `sms.read` | — | پیش‌نمایش مسیر در یک زمان |
| `irnoti.VoipRouting.ListGroupsAsync()` | `GET /voip/groups` | `sms.read` | — | گروه‌های زنگ |
| `irnoti.VoipRouting.CreateGroupAsync(new { … })` | `POST /voip/groups` | `sms.send` | — | ساخت گروه زنگ |
| `irnoti.VoipRouting.UpdateGroupAsync("id", new { … })` | `PUT /voip/groups/{id}` | `sms.send` | — | ویرایش گروه زنگ |
| `irnoti.VoipRouting.DeleteGroupAsync("id")` | `DELETE /voip/groups/{id}` | `sms.send` | — | حذف گروه زنگ |
| `irnoti.VoipRouting.ListIvrsAsync()` | `GET /voip/ivrs` | `sms.read` | — | منوهای صوتی (IVR) |
| `irnoti.VoipRouting.CreateIvrAsync(new { … })` | `POST /voip/ivrs` | `sms.send` | — | ساخت IVR |
| `irnoti.VoipRouting.UpdateIvrAsync("id", new { … })` | `PUT /voip/ivrs/{id}` | `sms.send` | — | ویرایش IVR |
| `irnoti.VoipRouting.DeleteIvrAsync("id")` | `DELETE /voip/ivrs/{id}` | `sms.send` | — | حذف IVR |
| `irnoti.VoipRouting.ListTimeConditionsAsync()` | `GET /voip/time-conditions` | `sms.read` | — | شرط‌های زمانی |
| `irnoti.VoipRouting.CreateTimeConditionAsync(new { … })` | `POST /voip/time-conditions` | `sms.send` | — | ساخت شرط زمانی |
| `irnoti.VoipRouting.UpdateTimeConditionAsync("id", new { … })` | `PUT /voip/time-conditions/{id}` | `sms.send` | — | ویرایش شرط زمانی |
| `irnoti.VoipRouting.DeleteTimeConditionAsync("id")` | `DELETE /voip/time-conditions/{id}` | `sms.send` | — | حذف شرط زمانی |
| `irnoti.VoipRouting.ListExtensionsAsync()` | `GET /voip/extensions` | `sms.read` | — | شماره‌های داخلی |
| `irnoti.VoipRouting.CreateExtensionAsync(new { … })` | `POST /voip/extensions` | `sms.send` | — | ساخت داخلی |
| `irnoti.VoipRouting.UpdateExtensionAsync("id", new { … })` | `PUT /voip/extensions/{id}` | `sms.send` | — | ویرایش داخلی |
| `irnoti.VoipRouting.DeleteExtensionAsync("id")` | `DELETE /voip/extensions/{id}` | `sms.send` | — | حذف داخلی |

## voipSip

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.VoipSip.ListAsync()` | `GET /voip/sip-accounts` | `sms.read` | — | حساب‌های SIP |
| `irnoti.VoipSip.CreateAsync(new { … })` | `POST /voip/sip-accounts` | `sms.send` | — | ساخت حساب SIP |
| `irnoti.VoipSip.UpdateAsync("id", new { … })` | `PATCH /voip/sip-accounts/{id}` | `sms.send` | — | تغییر داخلیِ حساب |
| `irnoti.VoipSip.ConfigAsync("id")` | `GET /voip/sip-accounts/{id}/config` | `sms.read` | — | تنظیمات اتصال سافت‌فون |
| `irnoti.VoipSip.CredentialsAsync("id")` | `POST /voip/sip-accounts/{id}/credentials` | `sms.send` | — | دریافت اطلاعات ورود |
| `irnoti.VoipSip.SyncAsync("id")` | `POST /voip/sip-accounts/{id}/sync` | `sms.send` | — | همگام‌سازی با مرکز تلفن |
| `irnoti.VoipSip.RotateAsync("id")` | `POST /voip/sip-accounts/{id}/rotate` | `sms.send` | — | چرخش رمز |
| `irnoti.VoipSip.DeleteAsync("id")` | `DELETE /voip/sip-accounts/{id}` | `sms.send` | — | حذف حساب SIP |
| `irnoti.VoipSip.SettingsAsync("id", new { … })` | `PUT /voip/sip-accounts/{id}/settings` | `sms.send` | — | تنظیم حساب SIP |

## voipLive

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.VoipLive.HangupAsync("id")` | `POST /voip/calls/{id}/hangup` | `sms.send` | — | قطع تماس |
| `irnoti.VoipLive.HoldAsync("id", new { … })` | `POST /voip/calls/{id}/hold` | `sms.send` | — | نگه‌داشتن تماس |
| `irnoti.VoipLive.TransferAsync("id", new { … })` | `POST /voip/calls/{id}/transfer` | `sms.send` | — | انتقال تماس |
| `irnoti.VoipLive.SpyAsync("id", new { … })` | `POST /voip/calls/{id}/spy` | `sms.send` | — | شنود سرپرست |
| `irnoti.VoipLive.ListConferencesAsync()` | `GET /voip/conferences` | `sms.read` | — | کنفرانس‌ها |
| `irnoti.VoipLive.CreateConferenceAsync(new { … })` | `POST /voip/conferences` | `sms.send` | — | ساخت کنفرانس |
| `irnoti.VoipLive.AddParticipantAsync("id", new { … })` | `POST /voip/conferences/{id}/participants` | `sms.send` | — | افزودن شرکت‌کننده |
| `irnoti.VoipLive.EndConferenceAsync("id")` | `POST /voip/conferences/{id}/end` | `sms.send` | — | پایان کنفرانس |

## voipCampaign

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.VoipCampaign.ListAsync()` | `GET /voip/campaigns` | `sms.read` | — | کمپین‌های تماس |
| `irnoti.VoipCampaign.CreateAsync(new { … })` | `POST /voip/campaigns` | `sms.send` | — | ساخت کمپین تماس |
| `irnoti.VoipCampaign.GetAsync("id")` | `GET /voip/campaigns/{id}` | `sms.read` | — | جزئیات کمپین |
| `irnoti.VoipCampaign.TargetsAsync("id", new { … })` | `GET /voip/campaigns/{id}/targets` | `sms.read` | — | مخاطبان کمپین |
| `irnoti.VoipCampaign.ResultsAsync("id")` | `GET /voip/campaigns/{id}/results` | `sms.read` | — | نتایج کمپین |
| `irnoti.VoipCampaign.StartAsync("id")` | `POST /voip/campaigns/{id}/start` | `sms.send` | — | شروع کمپین |
| `irnoti.VoipCampaign.PauseAsync("id")` | `POST /voip/campaigns/{id}/pause` | `sms.send` | — | توقف کمپین |
| `irnoti.VoipCampaign.CancelAsync("id")` | `POST /voip/campaigns/{id}/cancel` | `sms.send` | — | لغو کمپین |
| `irnoti.VoipCampaign.CreateVoiceConfirmAsync(new { … })` | `POST /voice-confirm` | `sms.send` | — | تأیید تلفنی |
| `irnoti.VoipCampaign.ListVoiceConfirmAsync()` | `GET /voice-confirm` | `sms.read` | — | فهرست تأییدهای تلفنی |
| `irnoti.VoipCampaign.GetVoiceConfirmAsync("id")` | `GET /voice-confirm/{id}` | `sms.read` | — | نتیجهٔ تأیید تلفنی |
| `irnoti.VoipCampaign.OtpVoicesAsync()` | `GET /voip/otp-voices` | `sms.read` | — | صداهای کد تأیید صوتی |

## voipRecords

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.VoipRecords.ListAsync(new { … })` | `GET /voip/recordings` | `sms.read` | — | ضبط‌ها و پیام‌های صوتی |
| `irnoti.VoipRecords.GetAsync("id")` | `GET /voip/recordings/{id}` | `sms.read` | — | جزئیات ضبط |
| `irnoti.VoipRecords.LinkAsync("id")` | `POST /voip/recordings/{id}/link` | `sms.read` | — | لینک موقت شنیدن |
| `irnoti.VoipRecords.TranscribeAsync("id")` | `POST /voip/recordings/{id}/transcribe` | `sms.send` | — | رونویسی ضبط |
| `irnoti.VoipRecords.DeleteAsync("id")` | `DELETE /voip/recordings/{id}` | `sms.send` | — | حذف ضبط |

## voipReports

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.VoipReports.SummaryAsync(new { … })` | `GET /voip/reports/summary` | `sms.read` | — | خلاصهٔ تماس‌ها |
| `irnoti.VoipReports.CallsAsync(new { … })` | `GET /voip/reports/calls` | `sms.read` | — | گزارش تماس‌ها |
| `irnoti.VoipReports.CsvAsync(new { … })` | `GET /voip/reports/calls.csv` | `sms.read` | — | خروجی CSV تماس‌ها |
| `irnoti.VoipReports.ListBlockAsync()` | `GET /voip/blocklist` | `sms.read` | — | فهرست مسدودی |
| `irnoti.VoipReports.AddBlockAsync(new { … })` | `POST /voip/blocklist` | `sms.send` | — | مسدود کردن شماره |
| `irnoti.VoipReports.RemoveBlockAsync("id")` | `DELETE /voip/blocklist/{id}` | `sms.send` | — | رفع مسدودی |
| `irnoti.VoipReports.PricingMineAsync()` | `GET /voip/pricing` | `sms.read` | — | تعرفهٔ VoIP حساب من |

## voipFlow

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.VoipFlow.ListAsync()` | `GET /voip/flows` | `sms.read` | — | بوم‌های مسیر تماس |
| `irnoti.VoipFlow.GetAsync("numberId")` | `GET /voip/flows/{numberId}` | `sms.read` | — | بوم یک شماره |
| `irnoti.VoipFlow.SaveAsync("numberId", new { … })` | `PUT /voip/flows/{numberId}` | `sms.send` | — | ذخیرهٔ پیش‌نویس بوم |
| `irnoti.VoipFlow.DeleteAsync("numberId")` | `DELETE /voip/flows/{numberId}` | `sms.send` | — | حذف بوم |
| `irnoti.VoipFlow.PublishAsync("numberId", new { … })` | `POST /voip/flows/{numberId}/publish` | `sms.send` | — | انتشار بوم |
| `irnoti.VoipFlow.UnpublishAsync("numberId")` | `POST /voip/flows/{numberId}/unpublish` | `sms.send` | — | لغو انتشار |
| `irnoti.VoipFlow.ImportAsync("numberId")` | `POST /voip/flows/{numberId}/import` | `sms.send` | — | درون‌ریزی مسیر موجود به بوم |
| `irnoti.VoipFlow.SimulateAsync("numberId", new { … })` | `POST /voip/flows/{numberId}/simulate` | `sms.read` | — | شبیه‌سازی تماس روی بوم |
| `irnoti.VoipFlow.CheckAsync(new { … })` | `POST /voip/flows/check` | `sms.read` | — | اعتبارسنجی نمودار |
| `irnoti.VoipFlow.LayoutAsync(new { … })` | `POST /voip/flows/layout` | `sms.read` | — | چیدمان خودکار نمودار |
| `irnoti.VoipFlow.AiAsync(new { … })` | `POST /voip/flows/ai/draft` | `sms.send` | — | پیش‌نویس هوشمند بوم |

## voipNotify

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.VoipNotify.ListSecretsAsync()` | `GET /voip/notify/secrets` | `sms.read` | — | رمزهای امضای وب‌هوک |
| `irnoti.VoipNotify.CreateSecretAsync(new { … })` | `POST /voip/notify/secrets` | `sms.send` | — | ساخت رمز امضا |
| `irnoti.VoipNotify.DeleteSecretAsync("id")` | `DELETE /voip/notify/secrets/{id}` | `sms.send` | — | حذف رمز امضا |
| `irnoti.VoipNotify.NotifyJobsAsync()` | `GET /voip/notify/jobs` | `sms.read` | — | اعلان‌های اخیر |
| `irnoti.VoipNotify.ListDialActionsAsync()` | `GET /voip/dial-actions` | `sms.read` | — | کدهای شماره‌گیری |
| `irnoti.VoipNotify.CreateDialActionAsync(new { … })` | `POST /voip/dial-actions` | `sms.send` | — | ساخت کد شماره‌گیری |
| `irnoti.VoipNotify.UpdateDialActionAsync("id", new { … })` | `PUT /voip/dial-actions/{id}` | `sms.send` | — | ویرایش کد شماره‌گیری |
| `irnoti.VoipNotify.DeleteDialActionAsync("id")` | `DELETE /voip/dial-actions/{id}` | `sms.send` | — | حذف کد شماره‌گیری |

## voipWorkspaces

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.VoipWorkspaces.ListAsync()` | `GET /voip/workspaces` | `sms.read` | — | فهرست پروژه‌های VoIP |
| `irnoti.VoipWorkspaces.CreateAsync(new { … })` | `POST /voip/workspaces` | `sms.send` | — | ساخت پروژهٔ VoIP |
| `irnoti.VoipWorkspaces.GetAsync("id")` | `GET /voip/workspaces/{id}` | `sms.read` | — | جزئیات پروژهٔ VoIP |
| `irnoti.VoipWorkspaces.RenameAsync("id", new { … })` | `PATCH /voip/workspaces/{id}` | `sms.send` | — | تغییر نام پروژهٔ VoIP |
| `irnoti.VoipWorkspaces.DeleteAsync("id")` | `DELETE /voip/workspaces/{id}` | `sms.send` | — | حذف پروژهٔ VoIP |
| `irnoti.VoipWorkspaces.RotateAgentAsync("id")` | `POST /voip/workspaces/{id}/agent/rotate` | `sms.send` | — | چرخش توکن عامل سانترال |
| `irnoti.VoipWorkspaces.GetServerAsync("id")` | `GET /voip/workspaces/{id}/server` | `sms.read` | — | خواندن تنظیم سرور |
| `irnoti.VoipWorkspaces.PutServerAsync("id", new { … })` | `PUT /voip/workspaces/{id}/server` | `sms.send` | — | ذخیرهٔ تنظیم سرور |
| `irnoti.VoipWorkspaces.AttachNumberAsync("id", new { … })` | `POST /voip/workspaces/{id}/numbers` | `sms.send` | — | اتصال شمارهٔ خریداری‌شده |
| `irnoti.VoipWorkspaces.DetachNumberAsync("id", "numberId")` | `DELETE /voip/workspaces/{id}/numbers/{numberId}` | `sms.send` | — | جدا کردن شماره از پروژه |
| `irnoti.VoipWorkspaces.RegisterOwnNumbersAsync("id", new { … })` | `POST /voip/workspaces/{id}/own-numbers` | `sms.send` | — | ثبت شماره‌های خودتان |
| `irnoti.VoipWorkspaces.CreateTrunkAsync("id", new { … })` | `POST /voip/workspaces/{id}/trunks` | `sms.send` | — | ساخت ترانک سفارشی |
| `irnoti.VoipWorkspaces.TrunkPlatformAsync("id", new { … })` | `POST /voip/workspaces/{id}/trunks/platform` | `sms.send` | — | ساخت ترانک روی شمارهٔ ما |
| `irnoti.VoipWorkspaces.UpdateTrunkAsync("id", "trunkId", new { … })` | `PUT /voip/workspaces/{id}/trunks/{trunkId}` | `sms.send` | — | ویرایش ترانک |
| `irnoti.VoipWorkspaces.LoginTrunkAsync("id", "trunkId")` | `POST /voip/workspaces/{id}/trunks/{trunkId}/login` | `sms.send` | — | ورود ترانک |
| `irnoti.VoipWorkspaces.SyncTrunkAsync("id", "trunkId")` | `POST /voip/workspaces/{id}/trunks/{trunkId}/sync` | `sms.send` | — | همگام‌سازی ترانک |
| `irnoti.VoipWorkspaces.CheckTrunkAsync("id")` | `POST /voip/workspaces/{id}/trunks/check` | `sms.read` | — | بررسی وضعیت ترانک‌ها |
| `irnoti.VoipWorkspaces.DeleteTrunkAsync("id", "trunkId")` | `DELETE /voip/workspaces/{id}/trunks/{trunkId}` | `sms.send` | — | حذف ترانک |
