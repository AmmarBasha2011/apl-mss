# مكتبة mss للغة APL

لقطات الشاشة السريعة. كلمات عربية للغة APL تلف حزمة Python الحقيقية `mss`.

## التثبيت

```
عمار مكتبة تحميل mss
```

أو من داخل مشروعك:

```apl
استورد mss
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `mss`، فلازم تكون متسطبة:

```
pip install mss
```

## الكلمات اللي بتضيفها

**249 عنصراً عربياً** (الدوال: 201، الثوابت: 48).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `إم_إس_إس_أساس_MSS` | `mss.base.MSS` | دالة |
| `إم_إس_إس_أساس_MSS_أغلق` | `mss.base.MSS.close` | دالة |
| `إم_إس_إس_أساس_MSS_جراب` | `mss.base.MSS.grab` | دالة |
| `إم_إس_إس_أساس_MSS_ساف` | `mss.base.MSS.save` | دالة |
| `إم_إس_إس_أساس_MSS_شوت` | `mss.base.MSS.shot` | دالة |
| `إم_إس_إس_أساس_MSS_يمبليمينتاتيون` | `mss.base.MSSImplementation` | دالة |
| `إم_إس_إس_أساس_MSS_يمبليمينتاتيون_أغلق` | `mss.base.MSSImplementation.close` | دالة |
| `إم_إس_إس_أساس_MSS_يمبليمينتاتيون_جراب` | `mss.base.MSSImplementation.grab` | دالة |
| `إم_إس_إس_أساس_MSS_يمبليمينتاتيون_كورسور` | `mss.base.MSSImplementation.cursor` | دالة |
| `إم_إس_إس_أساس_MSS_يمبليمينتاتيون_مونيتورس` | `mss.base.MSSImplementation.monitors` | دالة |
| `إم_إس_إس_استثناء_سكرين_شوت_خطأ` | `mss.exception.ScreenShotError` | دالة |
| `إم_إس_إس_تولس_إلى_بنج` | `mss.tools.to_png` | دالة |
| `إم_إس_إس_تولس_بارس_يديد` | `mss.tools.parse_edid` | دالة |
| `إم_إس_إس_داروين_CG_بوينت` | `mss.darwin.CGPoint` | دالة |
| `إم_إس_إس_داروين_CG_حجم` | `mss.darwin.CGSize` | دالة |
| `إم_إس_إس_داروين_CG_ريكت` | `mss.darwin.CGRect` | دالة |
| `إم_إس_إس_داروين_MSS` | `mss.darwin.MSS` | دالة |
| `إم_إس_إس_داروين_MSS_يمبل_داروين` | `mss.darwin.MSSImplDarwin` | دالة |
| `إم_إس_إس_داروين_MSS_يمبل_داروين_جراب` | `mss.darwin.MSSImplDarwin.grab` | دالة |
| `إم_إس_إس_داروين_MSS_يمبل_داروين_كورسور` | `mss.darwin.MSSImplDarwin.cursor` | دالة |
| `إم_إس_إس_داروين_MSS_يمبل_داروين_مونيتورس` | `mss.darwin.MSSImplDarwin.monitors` | دالة |
| `إم_إس_إس_داروين_كجفلوت` | `mss.darwin.cgfloat` | دالة |
| `إم_إس_إس_سكرينشوت_سكرين_شوت` | `mss.screenshot.ScreenShot` | دالة |
| `إم_إس_إس_سكرينشوت_سكرين_شوت_بيكسيل` | `mss.screenshot.ScreenShot.pixel` | دالة |
| `إم_إس_إس_سكرينشوت_سكرين_شوت_فروم_حجم` | `mss.screenshot.ScreenShot.from_size` | دالة |
| `إم_إس_إس_فاكتوري_مس` | `mss.factory.mss` | دالة |
| `إم_إس_إس_لينوكس_MSS` | `mss.linux.MSS` | دالة |
| `إم_إس_إس_لينوكس_أساس_MSS_يمبل_XCB_أساس` | `mss.linux.base.MSSImplXCBBase` | دالة |
| `إم_إس_إس_لينوكس_أساس_MSS_يمبل_XCB_أساس_أغلق` | `mss.linux.base.MSSImplXCBBase.close` | دالة |
| `إم_إس_إس_لينوكس_أساس_MSS_يمبل_XCB_أساس_كورسور` | `mss.linux.base.MSSImplXCBBase.cursor` | دالة |
| `إم_إس_إس_لينوكس_أساس_MSS_يمبل_XCB_أساس_مونيتورس` | `mss.linux.base.MSSImplXCBBase.monitors` | دالة |
| `إم_إس_إس_لينوكس_تشوس_يمبل` | `mss.linux.choose_impl` | دالة |
| `إم_إس_إس_لينوكس_كسجيتيماج_MSS_يمبل_X_جلب_يماج` | `mss.linux.xgetimage.MSSImplXGetImage` | دالة |
| `إم_إس_إس_لينوكس_كسجيتيماج_MSS_يمبل_X_جلب_يماج_جراب` | `mss.linux.xgetimage.MSSImplXGetImage.grab` | دالة |
| `إم_إس_إس_لينوكس_كسشمجيتيماج_MSS_يمبل_X_شم_جلب_يماج` | `mss.linux.xshmgetimage.MSSImplXShmGetImage` | دالة |
| `إم_إس_إس_لينوكس_كسشمجيتيماج_MSS_يمبل_X_شم_جلب_يماج_أغلق` | `mss.linux.xshmgetimage.MSSImplXShmGetImage.close` | دالة |
| `إم_إس_إس_لينوكس_كسشمجيتيماج_MSS_يمبل_X_شم_جلب_يماج_جراب` | `mss.linux.xshmgetimage.MSSImplXShmGetImage.grab` | دالة |
| `إم_إس_إس_لينوكس_كسشمجيتيماج_شم_ستاتوس` | `mss.linux.xshmgetimage.ShmStatus` | دالة |
| `إم_إس_إس_لينوكس_كسكب_بريفيتش_يكستينسيون_بيانات` | `mss.linux.xcb.prefetch_extension_data` | دالة |
| `إم_إس_إس_لينوكس_كسكب_جلب_سيتوب` | `mss.linux.xcb.get_setup` | دالة |
| `إم_إس_إس_لينوكس_كسكب_جلب_يكستينسيون_بيانات` | `mss.linux.xcb.get_extension_data` | دالة |
| `إم_إس_إس_لينوكس_كسكب_جينيرات_يد` | `mss.linux.xcb.generate_id` | دالة |
| `إم_إس_إس_لينوكس_كسكب_ديسكونيكت` | `mss.linux.xcb.disconnect` | دالة |
| `إم_إس_إس_لينوكس_كسكب_كونيكت` | `mss.linux.xcb.connect` | دالة |
| `إم_إس_إس_لينوكس_كسكب_ينتيرن_اتوم` | `mss.linux.xcb.intern_atom` | دالة |
| `إم_إس_إس_لينوكس_كسكب_ينيتياليز` | `mss.linux.xcb.initialize` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_اتوم` | `mss.linux.xcbgen.Atom` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_باكينج_ستور` | `mss.linux.xcbgen.BackingStore` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_بيكسماب` | `mss.linux.xcbgen.Pixmap` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_تيميستامب` | `mss.linux.xcbgen.Timestamp` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_جلب_بروبيرتي` | `mss.linux.xcbgen.get_property` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_جلب_بروبيرتي_ريبلي` | `mss.linux.xcbgen.GetPropertyReply` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_جلب_بروبيرتي_قيمة` | `mss.linux.xcbgen.get_property_value` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_جلب_جيوميتري` | `mss.linux.xcbgen.get_geometry` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_جلب_جيوميتري_ريبلي` | `mss.linux.xcbgen.GetGeometryReply` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_جلب_يماج` | `mss.linux.xcbgen.get_image` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_جلب_يماج_بيانات` | `mss.linux.xcbgen.get_image_data` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_جلب_يماج_ريبلي` | `mss.linux.xcbgen.GetImageReply` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_دراوابل` | `mss.linux.xcbgen.Drawable` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_ديبث` | `mss.linux.xcbgen.Depth` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_ديبث_فيسوالس` | `mss.linux.xcbgen.depth_visuals` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_ديبث_مكرر` | `mss.linux.xcbgen.DepthIterator` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_راندر_اوتبوت` | `mss.linux.xcbgen.RandrOutput` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_راندر_جلب_اوتبوت_بروبيرتي` | `mss.linux.xcbgen.randr_get_output_property` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_راندر_جلب_اوتبوت_بروبيرتي_بيانات` | `mss.linux.xcbgen.randr_get_output_property_data` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_راندر_جلب_اوتبوت_بروبيرتي_ريبلي` | `mss.linux.xcbgen.RandrGetOutputPropertyReply` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_راندر_جلب_اوتبوت_بريماري` | `mss.linux.xcbgen.randr_get_output_primary` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_راندر_جلب_اوتبوت_بريماري_ريبلي` | `mss.linux.xcbgen.RandrGetOutputPrimaryReply` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_راندر_جلب_اوتبوت_معلومات` | `mss.linux.xcbgen.randr_get_output_info` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_راندر_جلب_اوتبوت_معلومات_اسم` | `mss.linux.xcbgen.randr_get_output_info_name` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_راندر_جلب_اوتبوت_معلومات_ريبلي` | `mss.linux.xcbgen.RandrGetOutputInfoReply` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_راندر_جلب_اوتبوت_معلومات_كرتكس` | `mss.linux.xcbgen.randr_get_output_info_crtcs` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_راندر_جلب_اوتبوت_معلومات_كلونيس` | `mss.linux.xcbgen.randr_get_output_info_clones` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_راندر_جلب_اوتبوت_معلومات_موديس` | `mss.linux.xcbgen.randr_get_output_info_modes` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_راندر_جلب_سكرين_ريساورسيس` | `mss.linux.xcbgen.randr_get_screen_resources` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_راندر_جلب_سكرين_ريساورسيس_اوتبوتس` | `mss.linux.xcbgen.randr_get_screen_resources_outputs` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_راندر_جلب_سكرين_ريساورسيس_ريبلي` | `mss.linux.xcbgen.RandrGetScreenResourcesReply` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_راندر_جلب_سكرين_ريساورسيس_كرتكس` | `mss.linux.xcbgen.randr_get_screen_resources_crtcs` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_راندر_جلب_سكرين_ريساورسيس_كورينت` | `mss.linux.xcbgen.randr_get_screen_resources_current` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_راندر_جلب_سكرين_ريساورسيس_كورينت_اوتبوتس` | `mss.linux.xcbgen.randr_get_screen_resources_current_outputs` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_راندر_جلب_سكرين_ريساورسيس_كورينت_ريبلي` | `mss.linux.xcbgen.RandrGetScreenResourcesCurrentReply` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_راندر_جلب_سكرين_ريساورسيس_كورينت_كرتكس` | `mss.linux.xcbgen.randr_get_screen_resources_current_crtcs` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_راندر_جلب_سكرين_ريساورسيس_كورينت_موديس` | `mss.linux.xcbgen.randr_get_screen_resources_current_modes` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_راندر_جلب_سكرين_ريساورسيس_كورينت_ناميس` | `mss.linux.xcbgen.randr_get_screen_resources_current_names` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_راندر_جلب_سكرين_ريساورسيس_موديس` | `mss.linux.xcbgen.randr_get_screen_resources_modes` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_راندر_جلب_سكرين_ريساورسيس_ناميس` | `mss.linux.xcbgen.randr_get_screen_resources_names` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_راندر_جلب_كرتك_معلومات` | `mss.linux.xcbgen.randr_get_crtc_info` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_راندر_جلب_كرتك_معلومات_اوتبوتس` | `mss.linux.xcbgen.randr_get_crtc_info_outputs` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_راندر_جلب_كرتك_معلومات_بوسيبل` | `mss.linux.xcbgen.randr_get_crtc_info_possible` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_راندر_جلب_كرتك_معلومات_ريبلي` | `mss.linux.xcbgen.RandrGetCrtcInfoReply` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_راندر_جلب_مونيتورس` | `mss.linux.xcbgen.randr_get_monitors` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_راندر_جلب_مونيتورس_ريبلي` | `mss.linux.xcbgen.RandrGetMonitorsReply` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_راندر_جلب_مونيتورس_مونيتورس` | `mss.linux.xcbgen.randr_get_monitors_monitors` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_راندر_ضبط_إعداد` | `mss.linux.xcbgen.RandrSetConfig` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_راندر_كرتك` | `mss.linux.xcbgen.RandrCrtc` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_راندر_كونيكتيون` | `mss.linux.xcbgen.RandrConnection` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_راندر_كويري_فيرسيون` | `mss.linux.xcbgen.randr_query_version` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_راندر_كويري_فيرسيون_ريبلي` | `mss.linux.xcbgen.RandrQueryVersionReply` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_راندر_مونيتور_معلومات` | `mss.linux.xcbgen.RandrMonitorInfo` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_راندر_مونيتور_معلومات_اوتبوتس` | `mss.linux.xcbgen.randr_monitor_info_outputs` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_راندر_مونيتور_معلومات_مكرر` | `mss.linux.xcbgen.RandrMonitorInfoIterator` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_راندر_نمط` | `mss.linux.xcbgen.RandrMode` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_راندر_نمط_معلومات` | `mss.linux.xcbgen.RandrModeInfo` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_ريندير_بيكت_نوع` | `mss.linux.xcbgen.RenderPictType` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_ريندير_بيكتديبث` | `mss.linux.xcbgen.RenderPictdepth` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_ريندير_بيكتديبث_فيسوالس` | `mss.linux.xcbgen.render_pictdepth_visuals` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_ريندير_بيكتديبث_مكرر` | `mss.linux.xcbgen.RenderPictdepthIterator` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_ريندير_بيكتسكرين` | `mss.linux.xcbgen.RenderPictscreen` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_ريندير_بيكتسكرين_ديبثس` | `mss.linux.xcbgen.render_pictscreen_depths` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_ريندير_بيكتسكرين_مكرر` | `mss.linux.xcbgen.RenderPictscreenIterator` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_ريندير_بيكتفورمات` | `mss.linux.xcbgen.RenderPictformat` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_ريندير_بيكتفورمينفو` | `mss.linux.xcbgen.RenderPictforminfo` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_ريندير_بيكتفيسوال` | `mss.linux.xcbgen.RenderPictvisual` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_ريندير_ديريكتفورمات` | `mss.linux.xcbgen.RenderDirectformat` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_ريندير_سوب_بيكسيل` | `mss.linux.xcbgen.RenderSubPixel` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_ريندير_كويري_بيكت_فورماتس` | `mss.linux.xcbgen.render_query_pict_formats` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_ريندير_كويري_بيكت_فورماتس_ريبلي` | `mss.linux.xcbgen.RenderQueryPictFormatsReply` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_ريندير_كويري_بيكت_فورماتس_سكرينس` | `mss.linux.xcbgen.render_query_pict_formats_screens` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_ريندير_كويري_بيكت_فورماتس_سوبيكسيلس` | `mss.linux.xcbgen.render_query_pict_formats_subpixels` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_ريندير_كويري_بيكت_فورماتس_فورماتس` | `mss.linux.xcbgen.render_query_pict_formats_formats` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_ريندير_كويري_فيرسيون` | `mss.linux.xcbgen.render_query_version` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_ريندير_كويري_فيرسيون_ريبلي` | `mss.linux.xcbgen.RenderQueryVersionReply` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_سكرين` | `mss.linux.xcbgen.Screen` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_سكرين_الويد_ديبثس` | `mss.linux.xcbgen.screen_allowed_depths` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_سكرين_مكرر` | `mss.linux.xcbgen.ScreenIterator` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_سيتوب` | `mss.linux.xcbgen.Setup` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_سيتوب_بيكسماب_فورماتس` | `mss.linux.xcbgen.setup_pixmap_formats` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_سيتوب_روتس` | `mss.linux.xcbgen.setup_roots` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_سيتوب_فيندور` | `mss.linux.xcbgen.setup_vendor` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_سيتوب_مكرر` | `mss.linux.xcbgen.SetupIterator` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_شم_إنشاء_سيجمينت` | `mss.linux.xcbgen.shm_create_segment` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_شم_إنشاء_سيجمينت_ريبلي` | `mss.linux.xcbgen.ShmCreateSegmentReply` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_شم_إنشاء_سيجمينت_ريبلي_فدس` | `mss.linux.xcbgen.shm_create_segment_reply_fds` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_شم_اتاتش_فد` | `mss.linux.xcbgen.shm_attach_fd` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_شم_جلب_يماج` | `mss.linux.xcbgen.shm_get_image` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_شم_جلب_يماج_ريبلي` | `mss.linux.xcbgen.ShmGetImageReply` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_شم_ديتاتش` | `mss.linux.xcbgen.shm_detach` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_شم_سيج` | `mss.linux.xcbgen.ShmSeg` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_شم_كويري_فيرسيون` | `mss.linux.xcbgen.shm_query_version` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_شم_كويري_فيرسيون_ريبلي` | `mss.linux.xcbgen.ShmQueryVersionReply` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_فورمات` | `mss.linux.xcbgen.Format` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_فيسوال_كلاس` | `mss.linux.xcbgen.VisualClass` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_فيسوالتيب` | `mss.linux.xcbgen.Visualtype` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_فيسواليد` | `mss.linux.xcbgen.Visualid` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_كسفيكسيس_جلب_كورسور_يماج` | `mss.linux.xcbgen.xfixes_get_cursor_image` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_كسفيكسيس_جلب_كورسور_يماج_ريبلي` | `mss.linux.xcbgen.XfixesGetCursorImageReply` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_كسفيكسيس_جلب_كورسور_يماج_كورسور_يماج` | `mss.linux.xcbgen.xfixes_get_cursor_image_cursor_image` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_كسفيكسيس_كويري_فيرسيون` | `mss.linux.xcbgen.xfixes_query_version` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_كسفيكسيس_كويري_فيرسيون_ريبلي` | `mss.linux.xcbgen.XfixesQueryVersionReply` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_كولورماب` | `mss.linux.xcbgen.Colormap` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_كيكود` | `mss.linux.xcbgen.Keycode` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_نافذة` | `mss.linux.xcbgen.Window` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_نو_وبيراتيون` | `mss.linux.xcbgen.no_operation` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_يماج_فورمات` | `mss.linux.xcbgen.ImageFormat` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_يماج_وردير` | `mss.linux.xcbgen.ImageOrder` | دالة |
| `إم_إس_إس_لينوكس_كسكبجين_ينيتياليز` | `mss.linux.xcbgen.initialize` | دالة |
| `إم_إس_إس_لينوكس_كسكبهيلبيرس_XID` | `mss.linux.xcbhelpers.XID` | دالة |
| `إم_إس_إس_لينوكس_كسكبهيلبيرس_X_بروتو_خطأ` | `mss.linux.xcbhelpers.XProtoError` | دالة |
| `إم_إس_إس_لينوكس_كسكبهيلبيرس_X_خطأ` | `mss.linux.xcbhelpers.XError` | دالة |
| `إم_إس_إس_لينوكس_كسكبهيلبيرس_اري_فروم_كسكب` | `mss.linux.xcbhelpers.array_from_xcb` | دالة |
| `إم_إس_إس_لينوكس_كسكبهيلبيرس_جينيريك_خطأ_ستروكتور` | `mss.linux.xcbhelpers.GenericErrorStructure` | دالة |
| `إم_إس_إس_لينوكس_كسكبهيلبيرس_ديبيندس_عند` | `mss.linux.xcbhelpers.depends_on` | دالة |
| `إم_إس_إس_لينوكس_كسكبهيلبيرس_ريبلي_كوكي_أساس` | `mss.linux.xcbhelpers.ReplyCookieBase` | دالة |
| `إم_إس_إس_لينوكس_كسكبهيلبيرس_ريبلي_كوكي_أساس_ريبلي` | `mss.linux.xcbhelpers.ReplyCookieBase.reply` | دالة |
| `إم_إس_إس_لينوكس_كسكبهيلبيرس_فويد_كوكي` | `mss.linux.xcbhelpers.VoidCookie` | دالة |
| `إم_إس_إس_لينوكس_كسكبهيلبيرس_فويد_كوكي_تشيك` | `mss.linux.xcbhelpers.VoidCookie.check` | دالة |
| `إم_إس_إس_لينوكس_كسكبهيلبيرس_قائمة_فروم_كسكب` | `mss.linux.xcbhelpers.list_from_xcb` | دالة |
| `إم_إس_إس_لينوكس_كسكبهيلبيرس_كسكب_يرورس_كونتيكست` | `mss.linux.xcbhelpers.XcbErrorsContext` | دالة |
| `إم_إس_إس_لينوكس_كسكبهيلبيرس_كسكب_يكستينسيون` | `mss.linux.xcbhelpers.XcbExtension` | دالة |
| `إم_إس_إس_لينوكس_كسكبهيلبيرس_كوكي_أساس` | `mss.linux.xcbhelpers.CookieBase` | دالة |
| `إم_إس_إس_لينوكس_كسكبهيلبيرس_كوكي_أساس_تجاهل` | `mss.linux.xcbhelpers.CookieBase.discard` | دالة |
| `إم_إس_إس_لينوكس_كسكبهيلبيرس_كونيكتيون` | `mss.linux.xcbhelpers.Connection` | دالة |
| `إم_إس_إس_لينوكس_كسكبهيلبيرس_كويري_يكستينسيون_ريبلي` | `mss.linux.xcbhelpers.QueryExtensionReply` | دالة |
| `إم_إس_إس_لينوكس_كسكبهيلبيرس_ليب_كونتينير` | `mss.linux.xcbhelpers.LibContainer` | دالة |
| `إم_إس_إس_لينوكس_كسكبهيلبيرس_ليب_كونتينير_ريسيت` | `mss.linux.xcbhelpers.LibContainer.reset` | دالة |
| `إم_إس_إس_لينوكس_كسكبهيلبيرس_ليب_كونتينير_ينيتياليز` | `mss.linux.xcbhelpers.LibContainer.initialize` | دالة |
| `إم_إس_إس_لينوكس_كسكبهيلبيرس_ينتيرن_اتوم_ريبلي` | `mss.linux.xcbhelpers.InternAtomReply` | دالة |
| `إم_إس_إس_لينوكس_كسكبهيلبيرس_ينيتياليز_كسكب_تيبيد_فونك` | `mss.linux.xcbhelpers.initialize_xcb_typed_func` | دالة |
| `إم_إس_إس_لينوكس_كسليب_MSS_يمبل_كسليب` | `mss.linux.xlib.MSSImplXlib` | دالة |
| `إم_إس_إس_لينوكس_كسليب_MSS_يمبل_كسليب_أغلق` | `mss.linux.xlib.MSSImplXlib.close` | دالة |
| `إم_إس_إس_لينوكس_كسليب_MSS_يمبل_كسليب_جراب` | `mss.linux.xlib.MSSImplXlib.grab` | دالة |
| `إم_إس_إس_لينوكس_كسليب_MSS_يمبل_كسليب_كورسور` | `mss.linux.xlib.MSSImplXlib.cursor` | دالة |
| `إم_إس_إس_لينوكس_كسليب_MSS_يمبل_كسليب_مونيتورس` | `mss.linux.xlib.MSSImplXlib.monitors` | دالة |
| `إم_إس_إس_لينوكس_كسليب_XID` | `mss.linux.xlib.XID` | دالة |
| `إم_إس_إس_لينوكس_كسليب_XRR_سكرين_ريساورسيس` | `mss.linux.xlib.XRRScreenResources` | دالة |
| `إم_إس_إس_لينوكس_كسليب_XRR_كرتك_معلومات` | `mss.linux.xlib.XRRCrtcInfo` | دالة |
| `إم_إس_إس_لينوكس_كسليب_XRR_نمط_معلومات` | `mss.linux.xlib.XRRModeInfo` | دالة |
| `إم_إس_إس_لينوكس_كسليب_X_خطأ` | `mss.linux.xlib.XError` | دالة |
| `إم_إس_إس_لينوكس_كسليب_X_خطأ_يفينت` | `mss.linux.xlib.XErrorEvent` | دالة |
| `إم_إس_إس_لينوكس_كسليب_X_ستاتوس` | `mss.linux.xlib.XStatus` | دالة |
| `إم_إس_إس_لينوكس_كسليب_X_فيكسيس_كورسور_يماج` | `mss.linux.xlib.XFixesCursorImage` | دالة |
| `إم_إس_إس_لينوكس_كسليب_X_منطقي` | `mss.linux.xlib.XBool` | دالة |
| `إم_إس_إس_لينوكس_كسليب_X_نافذة_اتريبوتيس` | `mss.linux.xlib.XWindowAttributes` | دالة |
| `إم_إس_إس_لينوكس_كسليب_X_يماج` | `mss.linux.xlib.XImage` | دالة |
| `إم_إس_إس_لينوكس_كسليب_ديسبلي` | `mss.linux.xlib.Display` | دالة |
| `إم_إس_إس_لينوكس_كسليب_سكرين` | `mss.linux.xlib.Screen` | دالة |
| `إم_إس_إس_لينوكس_كسليب_فيسوال` | `mss.linux.xlib.Visual` | دالة |
| `إم_إس_إس_موديلس_بوس` | `mss.models.Pos` | دالة |
| `إم_إس_إس_موديلس_حجم` | `mss.models.Size` | دالة |
| `إم_إس_إس_نوافذ_MSS` | `mss.windows.MSS` | دالة |
| `إم_إس_إس_نوافذ_تشوس_يمبل` | `mss.windows.choose_impl` | دالة |
| `إم_إس_إس_أساس_TYPE_تشيكينج` | `mss.base.TYPE_CHECKING` | ثابت |
| `إم_إس_إس_أساس_وباكوي` | `mss.base.OPAQUE` | ثابت |
| `إم_إس_إس_تولس_TYPE_تشيكينج` | `mss.tools.TYPE_CHECKING` | ثابت |
| `إم_إس_إس_داروين_IMAGE_خيارات` | `mss.darwin.IMAGE_OPTIONS` | ثابت |
| `إم_إس_إس_داروين_MAC_فيرسيون_كاتالينا` | `mss.darwin.MAC_VERSION_CATALINA` | ثابت |
| `إم_إس_إس_داروين_TYPE_تشيكينج` | `mss.darwin.TYPE_CHECKING` | ثابت |
| `إم_إس_إس_سكرينشوت_TYPE_تشيكينج` | `mss.screenshot.TYPE_CHECKING` | ثابت |
| `إم_إس_إس_لينوكس_أساس_ALL_بلانيس` | `mss.linux.base.ALL_PLANES` | ثابت |
| `إم_إس_إس_لينوكس_أساس_TYPE_تشيكينج` | `mss.linux.base.TYPE_CHECKING` | ثابت |
| `إم_إس_إس_لينوكس_أساس_سوبورتيد_BITS_PER_PIXEL` | `mss.linux.base.SUPPORTED_BITS_PER_PIXEL` | ثابت |
| `إم_إس_إس_لينوكس_أساس_سوبورتيد_BLUE_MASK` | `mss.linux.base.SUPPORTED_BLUE_MASK` | ثابت |
| `إم_إس_إس_لينوكس_أساس_سوبورتيد_GREEN_MASK` | `mss.linux.base.SUPPORTED_GREEN_MASK` | ثابت |
| `إم_إس_إس_لينوكس_أساس_سوبورتيد_RED_MASK` | `mss.linux.base.SUPPORTED_RED_MASK` | ثابت |
| `إم_إس_إس_لينوكس_بلينماسك` | `mss.linux.PLAINMASK` | ثابت |
| `إم_إس_إس_لينوكس_زبيكسماب` | `mss.linux.ZPIXMAP` | ثابت |
| `إم_إس_إس_لينوكس_كسشمجيتيماج_ALL_بلانيس` | `mss.linux.xshmgetimage.ALL_PLANES` | ثابت |
| `إم_إس_إس_لينوكس_كسشمجيتيماج_PROT_READ` | `mss.linux.xshmgetimage.PROT_READ` | ثابت |
| `إم_إس_إس_لينوكس_كسشمجيتيماج_TYPE_تشيكينج` | `mss.linux.xshmgetimage.TYPE_CHECKING` | ثابت |
| `إم_إس_إس_لينوكس_كسكب_RANDR_MAJOR_فيرسيون` | `mss.linux.xcb.RANDR_MAJOR_VERSION` | ثابت |
| `إم_إس_إس_لينوكس_كسكب_RANDR_MINOR_فيرسيون` | `mss.linux.xcb.RANDR_MINOR_VERSION` | ثابت |
| `إم_إس_إس_لينوكس_كسكب_SHM_MAJOR_فيرسيون` | `mss.linux.xcb.SHM_MAJOR_VERSION` | ثابت |
| `إم_إس_إس_لينوكس_كسكب_SHM_MINOR_فيرسيون` | `mss.linux.xcb.SHM_MINOR_VERSION` | ثابت |
| `إم_إس_إس_لينوكس_كسكب_XCB_CONN_ERROR` | `mss.linux.xcb.XCB_CONN_ERROR` | ثابت |
| `إم_إس_إس_لينوكس_كسكب_XCB_CONN_كلوسيد_EXT_نوتسوبورتيد` | `mss.linux.xcb.XCB_CONN_CLOSED_EXT_NOTSUPPORTED` | ثابت |
| `إم_إس_إس_لينوكس_كسكب_XCB_CONN_كلوسيد_MEM_ينسوفيسينت` | `mss.linux.xcb.XCB_CONN_CLOSED_MEM_INSUFFICIENT` | ثابت |
| `إم_إس_إس_لينوكس_كسكب_XCB_CONN_كلوسيد_PARSE_ERR` | `mss.linux.xcb.XCB_CONN_CLOSED_PARSE_ERR` | ثابت |
| `إم_إس_إس_لينوكس_كسكب_XCB_CONN_كلوسيد_REQ_LEN_يكسيد` | `mss.linux.xcb.XCB_CONN_CLOSED_REQ_LEN_EXCEED` | ثابت |
| `إم_إس_إس_لينوكس_كسكب_XCB_CONN_كلوسيد_فدباسينج_فيليد` | `mss.linux.xcb.XCB_CONN_CLOSED_FDPASSING_FAILED` | ثابت |
| `إم_إس_إس_لينوكس_كسكب_XCB_CONN_كلوسيد_ينفاليد_سكرين` | `mss.linux.xcb.XCB_CONN_CLOSED_INVALID_SCREEN` | ثابت |
| `إم_إس_إس_لينوكس_كسكب_ريندير_MAJOR_فيرسيون` | `mss.linux.xcb.RENDER_MAJOR_VERSION` | ثابت |
| `إم_إس_إس_لينوكس_كسكب_ريندير_MINOR_فيرسيون` | `mss.linux.xcb.RENDER_MINOR_VERSION` | ثابت |
| `إم_إس_إس_لينوكس_كسكب_كسفيكسيس_MAJOR_فيرسيون` | `mss.linux.xcb.XFIXES_MAJOR_VERSION` | ثابت |
| `إم_إس_إس_لينوكس_كسكب_كسفيكسيس_MINOR_فيرسيون` | `mss.linux.xcb.XFIXES_MINOR_VERSION` | ثابت |
| `إم_إس_إس_لينوكس_كسكبجين_RANDR_MAJOR_فيرسيون` | `mss.linux.xcbgen.RANDR_MAJOR_VERSION` | ثابت |
| `إم_إس_إس_لينوكس_كسكبجين_RANDR_MINOR_فيرسيون` | `mss.linux.xcbgen.RANDR_MINOR_VERSION` | ثابت |
| `إم_إس_إس_لينوكس_كسكبجين_SHM_MAJOR_فيرسيون` | `mss.linux.xcbgen.SHM_MAJOR_VERSION` | ثابت |
| `إم_إس_إس_لينوكس_كسكبجين_SHM_MINOR_فيرسيون` | `mss.linux.xcbgen.SHM_MINOR_VERSION` | ثابت |
| `إم_إس_إس_لينوكس_كسكبجين_ريندير_MAJOR_فيرسيون` | `mss.linux.xcbgen.RENDER_MAJOR_VERSION` | ثابت |
| `إم_إس_إس_لينوكس_كسكبجين_ريندير_MINOR_فيرسيون` | `mss.linux.xcbgen.RENDER_MINOR_VERSION` | ثابت |
| `إم_إس_إس_لينوكس_كسكبجين_كسفيكسيس_MAJOR_فيرسيون` | `mss.linux.xcbgen.XFIXES_MAJOR_VERSION` | ثابت |
| `إم_إس_إس_لينوكس_كسكبجين_كسفيكسيس_MINOR_فيرسيون` | `mss.linux.xcbgen.XFIXES_MINOR_VERSION` | ثابت |
| `إم_إس_إس_لينوكس_كسكبهيلبيرس_TYPE_تشيكينج` | `mss.linux.xcbhelpers.TYPE_CHECKING` | ثابت |
| `إم_إس_إس_لينوكس_كسليب_BITS_PER_بيكسيلس_32` | `mss.linux.xlib.BITS_PER_PIXELS_32` | ثابت |
| `إم_إس_إس_لينوكس_كسليب_TYPE_تشيكينج` | `mss.linux.xlib.TYPE_CHECKING` | ثابت |
| `إم_إس_إس_لينوكس_كسليب_X_FIRST_يكستينسيون_وبكود` | `mss.linux.xlib.X_FIRST_EXTENSION_OPCODE` | ثابت |
| `إم_إس_إس_لينوكس_كسليب_بلينماسك` | `mss.linux.xlib.PLAINMASK` | ثابت |
| `إم_إس_إس_لينوكس_كسليب_زبيكسماب` | `mss.linux.xlib.ZPIXMAP` | ثابت |
| `إم_إس_إس_موديلس_TYPE_تشيكينج` | `mss.models.TYPE_CHECKING` | ثابت |
