!(function () {
  var t = function () {
    return (() => {
      var t = {
          3962: (t, e, i) => {
            t.exports = function (t, e, a) {
              "use strict";
              (Object.defineProperty(e, "__esModule", { value: !0 }),
                (e.default = void 0));
              var s = l(a("@app-module/system.app")),
                o = l(a("@app-module/system.storage")),
                n = l(a("@app-module/system.router")),
                r =
                  (l(a("@app-module/system.image")),
                  l(a("@app-module/system.share")),
                  l(a("@app-module/service.pay")),
                  l(a("@app-module/system.device")),
                  l(a("@app-module/system.fetch"))),
                p = l(a("@app-module/service.ad")),
                d = (l(i(2335)), l(i(4677)));
              function l(t) {
                return t && t.__esModule ? t : { default: t };
              }
              let c = null,
                h = !1;
              var u = {
                data: {
                  showTips: !1,
                  mExitTime: 0,
                  pos: 0,
                  showOneBar: !1,
                  showTwoBar: !1,
                  showSettingBar: !1,
                  tabList: [
                    { txt: "卡路里计算" },
                    { txt: "女性健康" },
                    { txt: "宝贝成长" },
                  ],
                  showSplashUi: !1,
                  loadNativeAd: !1,
                  isTgUser: !1,
                  showComplaintDialog: !1,
                  black_device_user: "",
                  showTgPoster: !1,
                  showPos: 0,
                  banClick: !1,
                  showLoading: !1,
                  uzh: "",
                  qudao: "",
                  jlet: "",
                  bil: "",
                  gtpy: "",
                  ketp: "",
                  spse: "",
                  pid: "",
                  dhhUserId: "",
                  xmk: "",
                  zx: "",
                  uasf: "",
                  lny: "",
                  clickid: "",
                  vcjdh: "",
                  bil: "1",
                  vPos: 0,
                  tomi: "0",
                  loadAllAd: 0,
                  loadSuccessAd: 0,
                  mubanAdList: [],
                  adList: [],
                  showAdList: [],
                  showAdLength: 0,
                  quickAppAd: {},
                  useTestAd: "0",
                  nativeAdIdList: [],
                  loadedNativeAdIdList: [],
                  nativeAdMuBanIdList: [],
                  loadedNativeAdMuBanIdList: [],
                  adLoading: !0,
                  isShowCenterAd: !0,
                  adLoadedNum: 0,
                  bgSrc: "/images/icon_fat_cal_poster.png",
                  tabPos: 0,
                  autoPlay: [!1, !1, !1],
                },
                computed: {
                  topAdStyle: () =>
                    "position: absolute;width:256px;height:192px;top:40px;left: 118px;",
                  midAdStyle: () =>
                    "position: absolute;width: 50%;height:100px;bottom:0;left:0;",
                  bottomAdStyle: () =>
                    "position: absolute;width: 50%;height:100px;bottom:0;right:0;",
                  showedTopStyle() {
                    return `\n          position: absolute;\n          left: 103.75px;\n          right: 0 ;\n          top: 75px;\n          width: 75%;\n          height: 145px;\n          transform: rotateX(180deg);\n          opacity: ${this.tomi};\n        `;
                  },
                  showedNativeTopStyle: () =>
                    "width: 100%; height: 100%;background-color: rgb(240, 240, 240);transform: scale(1.2);",
                  showedCenterStyle() {
                    return `\n          position: absolute;\n          left: 0;\n          top: 410px;\n          width: 100%;\n          height: 200px;\n          opacity: ${this.tomi};\n        `;
                  },
                  showedBottomStyle() {
                    return `\n          position: absolute;\n          top: unset;\n          left: 0;\n          bottom: 0;\n          width: 100%;\n          height: 180px;\n          opacity: ${this.tomi};\n        `;
                  },
                },
                onInit() {
                  ((this.$app.$def.data.qzcus = this.qzcus),
                    "1.0.0.1" === s.default.getInfo().versionName &&
                      ((this.jlet = "1"),
                      (this.uzh = "1"),
                      (this.qudao = "xiaomi"),
                      (this.xmk = "23"),
                      (this.lny = "0"),
                      (this.pid = "sfsaf"),
                      (this.bil = "8"),
                      (this.spse = "7"),
                      this.$app.useTestAd()),
                    ("1.0.0.1" !== s.default.getInfo().versionName &&
                      "1" !== this.useTestAd &&
                      "1" !== this.tomi) ||
                      (this.tomi = 0.5),
                    s.default.getInfo().versionName,
                    "1" === this.useTestAd && this.$app.useTestAd(),
                    this.initData(),
                    o.default.get({
                      key: "black_device_user",
                      success: (t) => {
                        t && (this.black_device_user = !0);
                      },
                    }),
                    this.tgInit(),
                    this.$nextTick((t) => {
                      this.jasfasf || ((this.jasfasf = !0), this.loadAd());
                    }));
                },
                watchAdLoad(t) {
                  3 === t &&
                    (this.$app.$tda.track("page_show", {
                      from_module: "红包海报页",
                      poster_pos: this.showPos,
                      ad_num: this.showAdList.filter((t) => !!t).length,
                    }),
                    (this.adLoadedNum = 0));
                },
                handleSetting() {
                  this.$app.$commonUtil.isFastClick() ||
                    n.default.push({ uri: "/setting" });
                },
                emitChangeBg(t) {
                  (this.$app.$commonUtil.log("message = " + t.detail.bgSrc),
                    (this.bgSrc = t.detail.bgSrc));
                },
                changeTab(t) {
                  this.tabPos = t.index;
                  for (let t = 0; t < this.autoPlay.length; t++)
                    t === this.tabPos
                      ? this.autoPlay.splice(t, 1, !0)
                      : this.autoPlay.splice(t, 1, !1);
                  (console.log("message = " + this.tabPos),
                    this.$broadcast("changeMainBg", { pos: this.tabPos }));
                },
                tgInit() {
                  "1" === this.uzh &&
                    ((this.$app.$def.data.userTg = !0),
                    (this.$app.$def.data.pid = this.pid),
                    s.default.getInfo().versionName,
                    this.agreeIntoApp(),
                    this.ffInit(),
                    this.$app.$dhh.dhh_IsDangerousDevice()
                      ? (this.loadNativeAd = !0)
                      : ((this.showSplashUi = !0),
                        (this.isTgUser = !0),
                        setTimeout(() => {
                          if (this.black_device_user || "1" === this.ksaja)
                            return (
                              (this.$app.$def.data.userTg = !1),
                              void (
                                this.destroy ||
                                ((this.destroy = !0),
                                n.default.replace({
                                  uri: "/flash_null",
                                  params: { agw: "4aw" },
                                }))
                              )
                            );
                          ((this.showSplashUi = !1),
                            this.$app.$dhh.dhh_IsDangerousDevice()
                              ? (this.loadNativeAd = !0)
                              : "7" === this.spse &&
                                (this.$watch("adLoadedNum", "watchAdLoad"),
                                this.loadRedPoster()));
                        }, 1e3),
                        this.$app.setReportParmas({
                          vcjdh: this.vcjdh,
                          bil: parseInt(this.bil),
                          qudao: this.qudao,
                          jlet: this.jlet,
                          ketp: this.ketp,
                          gtpy: this.gtpy,
                          akey: this.akey,
                          callback: this.callback,
                          tid: this.tid,
                          pid: this.pid,
                          uzh: this.uzh,
                        }),
                        setTimeout(() => {
                          if ("" !== this.gtpy) {
                            if ("xiaomi" === this.qudao && "" !== this.xmk) {
                              let t = new Date().getTime() / 1e3;
                              ((t = Math.trunc(t) + ""),
                                setTimeout(() => {
                                  $utils.getDhhOppoData({
                                    appid: this.$app.$def.data.appId,
                                    secret: this.$app.$def.data.secretId,
                                    timeStamp: t,
                                    success: (t, e) => {
                                      ((this.$app.$def.data.callback_url =
                                        $utils.encodeURI(t.callback)),
                                        (this.$app.$def.data.oaid = e),
                                        this.$app.reportXiaomi(this.gtpy));
                                    },
                                    fail: (t, e) => {},
                                  });
                                }, 2e3));
                            }
                            this.$app.reportJuliang(this.gtpy);
                          }
                        }, 300)));
                },
                getAdStyle(t, e) {
                  const i = new Map();
                  return (
                    i.set(0, e ? this.topAdStyle : this.showedBottomStyle),
                    i.set(
                      1,
                      e
                        ? this.midAdStyle
                        : this.showAdList[0].adUnitId
                          ? this.showedTopStyle
                          : this.showedBottomStyle,
                    ),
                    i.set(
                      2,
                      e
                        ? this.bottomAdStyle
                        : this.showAdList[0] && this.showAdList[1]
                          ? this.showedCenterStyle
                          : this.showAdList[0] || this.showAdList[1]
                            ? this.showedTopStyle
                            : this.showedBottomStyle,
                    ),
                    i.get(t)
                  );
                },
                getClickPos(t) {
                  const e = new Map();
                  return (
                    e.set(0, "下"),
                    e.set(1, this.showAdList[0].adUnitId ? "上" : "下"),
                    e.set(
                      2,
                      this.showAdList[0] && this.showAdList[1]
                        ? "中"
                        : this.showAdList[0] || this.showAdList[1]
                          ? "上"
                          : "下",
                    ),
                    e.get(t)
                  );
                },
                loadRedPoster() {
                  try {
                    this.$element("stack").requestFullscreen({
                      screenOrientation: "portrait",
                    });
                  } catch (t) {}
                  this.showTgPoster = !0;
                  let t = setInterval(() => {
                    this.$app.$dhh.dhh_IsDangerousDevice() &&
                      ((this.showTgPoster = !1),
                      this.$page.exitFullscreen(),
                      (this.loadNativeAd = !0),
                      clearInterval(t));
                  }, 500);
                  this.$visible
                    ? this.initPoster()
                    : ((this.$app.$def.data.adBreak = !0),
                      this.$app.$def.data.haulback &&
                        this.$app.$def.data.haulback.count &&
                        (this.$app.handleHaulBack(2),
                        this.$app.cancelOnceHaulBack()));
                },
                initPoster() {
                  ((this.showLoading = !0),
                    d.default.init(this, () => {
                      if (this.showLoading) {
                        this.showLoading = !1;
                        let t = d.default.chooseAd(!0);
                        0 == t.length
                          ? this.posterOver()
                          : setTimeout(() => {
                              (t.forEach((t) => (t.key.adLoading = !0)),
                                (this.showAdList = t));
                            }, 500);
                      }
                    }));
                },
                ffInit() {
                  if ("" === this.qudao)
                    this.$app.$dhh.dhh_setDangerous(!0, "渠道空", "1");
                  else if ("xiaomi" === this.qudao)
                    "" === this.xmk && "" === this.zx
                      ? this.$app.$dhh.dhh_setDangerous(!0, "xmkzx", "1")
                      : "" !== this.xmk &&
                        "1" !== this.uasf &&
                        ((this.$app.$def.data.xmk = this.xmk),
                        setTimeout(() => {
                          let t = new Date().getTime() / 1e3;
                          ((t = Math.trunc(t) + ""),
                            $utils.getDhhOppoData({
                              appid: this.$app.$def.data.appId,
                              secret: this.$app.$def.data.secretId,
                              timeStamp: t,
                              success: (t, e) => {},
                              fail: (t, e) => {
                                "查询失败1" === t &&
                                  "1" === this.lny &&
                                  this.$app.$dhh.dhh_setDangerous(
                                    !0,
                                    "xmJcNull",
                                    "1",
                                  );
                              },
                            }));
                        }, 2e3));
                  else if ("juliang" === this.qudao) {
                    let t = this.customDecode(this.dhhUserId);
                    if (
                      (void 0 !== this.clickid &&
                      null !== this.clickid &&
                      "" !== this.clickid
                        ? "__CLICKID__" === this.clickid
                          ? this.$app.$dhh.dhh_setDangerous(
                              !0,
                              "jl_error1",
                              "1",
                            )
                          : (this.vcjdh = this.clickid)
                        : this.$app.$dhh.dhh_setDangerous(
                            !0,
                            "clickid_non",
                            "1",
                          ),
                      this.vcjdh)
                    )
                      if (t) {
                        if (
                          this.vcjdh.length <= 60 ||
                          this.$app.$commonUtil.getDXSize(this.vcjdh) <= 20
                        )
                          return void this.$app.$dhh.dhh_setDangerous(
                            !0,
                            "jl_clickid_length_error",
                            "1",
                          );
                        let e = new Date().getTime() - 18e5,
                          i = new Date().getTime() + 18e5;
                        t > e && t < i
                          ? this.checkJuliang()
                          : this.$app.$dhh.dhh_setDangerous(
                              !0,
                              "jl_timeout",
                              "1",
                            );
                      } else
                        this.$app.$dhh.dhh_setDangerous(
                          !0,
                          "jl_time_error",
                          "1",
                        );
                    else
                      this.$app.$dhh.dhh_setDangerous(
                        !0,
                        "jl_clickid_null",
                        "1",
                      );
                  } else
                    "ks" === this.qudao ||
                      "gdt" === this.qudao ||
                      "baidu" === this.qudao ||
                      "qutt" === this.qudao ||
                      this.$app.$dhh.dhh_setDangerous(!0, "qudao_error", "1");
                },
                checkJuliang() {
                  let t = "";
                  (this.$app.$dhh.getOaid((e) => {
                    t = e;
                  }),
                    $utils.getQuDaoData({
                      dhhAppid: this.$app.$def.data.appId,
                      dhhSecret: this.$app.$def.data.secretId,
                      oaid: decodeURIComponent(this.vcjdh),
                      success: (e) => {
                        if (e)
                          o.default.get({
                            key: "user_qudao_id",
                            success: (i) => {
                              if (-1 !== i.indexOf(this.vcjdh + "yyyyy"));
                              else if (
                                i &&
                                "" !== t &&
                                e.userId &&
                                e.userId === t
                              );
                              else {
                                if (
                                  (i || console.log("用户删除数据"),
                                  "1.0.0.1" === s.default.getInfo().versionName)
                                )
                                  return;
                                this.$app.$dhh.dhh_setDangerous(
                                  !0,
                                  "jl_clickid_different",
                                  "2",
                                );
                              }
                            },
                          });
                        else {
                          let e = new Date().getTime(),
                            i = this.vcjdh;
                          -1 !== this.vcjdh.indexOf("&") &&
                            (i = encodeURIComponent(this.vcjdh));
                          let a = `https://support.8fenyi.cn/app/comm/gdt?dhhAppid=${this.$app.$def.data.appId}&oaid=${i}&brand=xiaomi&time=${e}`;
                          ("" !== t && (a = a + "&userId=" + t),
                            r.default.fetch({ url: a }),
                            o.default.get({
                              key: "user_qudao_id",
                              success: (t) => {
                                o.default.set({
                                  key: "user_qudao_id",
                                  value: t + this.vcjdh + "yyyyy",
                                });
                              },
                            }));
                        }
                      },
                      fail: (t) => {
                        this.$app.$commonUtil.log("msg" + t);
                      },
                    }));
                },
                customDecode: (t) =>
                  "dhhtest" === t
                    ? new Date().getTime()
                    : t.length > 10 &&
                        ((t = (t = (t = (t = (t = (t = (t = (t = (t = (t = (t =
                          t.substring(4)).replace(/4/g, "8")).replace(
                          /9/g,
                          "5",
                        )).replace(/3/g, "2")).replace(/c/g, "1")).replace(
                          /zn/g,
                          "0",
                        )).replace(/dgf/g, "3")).replace(/tbu/g, "4")).replace(
                          /oa/g,
                          "6",
                        )).replace(/sl/g, "7")).replace(/vw/g, "9")),
                        parseInt(t))
                      ? parseInt(t)
                      : "",
                initData() {
                  ((this.showOneBar = 0 === this.pos),
                    (this.showTwoBar = 1 === this.pos),
                    (this.showSettingBar = 2 === this.pos),
                    o.default.get({
                      key: "versionName",
                      success: (t) => {
                        s.default.getInfo().versionName !== t
                          ? (this.showTips = "1" !== this.uzh)
                          : this.initSdk();
                      },
                    }));
                },
                agreeIntoApp() {
                  ((this.showTips = !1),
                    o.default.set({
                      key: "versionName",
                      value: s.default.getInfo().versionName,
                    }),
                    this.initSdk());
                },
                initSdk() {},
                onBackPress() {
                  var t = new Date().getTime();
                  return (
                    t - this.mExitTime > 2e3 &&
                    ((this.mExitTime = t),
                    this.$app.$commonUtil.showToast("再按一次退出"),
                    !0)
                  );
                },
                onHide() {
                  (clearTimeout(c), (c = setTimeout(() => {}, 2e3)));
                },
                onShow() {
                  (this.$app.$def.data.adBreak &&
                    ((this.$app.$def.data.adBreak = !1), this.initPoster()),
                    this.$app.$def.data.adClickLeave && this.handleNextPage(),
                    (this.$app.$def.data.adClickLeave = !1));
                },
                clickComplaint() {
                  this.showComplaintDialog = !0;
                },
                adLoad() {
                  this.$app.$commonUtil.log("adLoad");
                },
                adError(t, e, i) {
                  (this.adLoadedNum++,
                    this.$app.$commonUtil.showToastTest(
                      `广告曝光失败：${e.errMsg}`,
                    ),
                    this.$app.$commonUtil.log("曝光失败evt======", e),
                    this.showAdList.splice(
                      this.showAdList.findIndex(
                        (t) => t.adUnitId === i.adUnitId,
                      ),
                      1,
                      !1,
                    ));
                  const a = {
                    from_module: "红包海报页",
                    ad_format: 0 === i.type ? "原生模板" : "原生自渲染",
                    ad_id: i.adUnitId,
                    poster_pos: this.showPos,
                    adObj: i.adObj,
                    error_info: e.errMsg,
                  };
                  this.$app.$tda.track("ad_error", a);
                  let s = this.showAdList.filter((t) => !1 === t).length;
                  3 === s &&
                    (d.default.nextPage(),
                    setTimeout(() => {
                      this.handleNextPage();
                    }, 1e3));
                },
                adClick(t, e, i) {
                  (this.$app.$commonUtil.showToastTest(
                    `广告成功点击click_${t + 1}_${e}`,
                  ),
                    (this.$app.$def.data.adClickLeave = !0),
                    this.$app.$commonUtil.log(
                      "埋点adClick ad_num===" +
                        this.showAdList.filter((t) => !!t).length,
                    ),
                    this.$app.$def.data.haulback.type ||
                      setTimeout(() => {
                        this.$app.cancelOnceHaulBack();
                      }, 500));
                  const a = this.getClickPos(t);
                  setTimeout(() => {
                    let t = "跳转类";
                    !this.$app.$def.data.isBackground &&
                      this.$app.$def.data.adClickLeave &&
                      (this.$app.handleRewardVideoPlay(
                        this.$app.$def.data.installedRewardAd,
                        1,
                        (t) => {
                          t || this.handleNextPage();
                        },
                      ),
                      (t = "下载类"),
                      (this.$app.$def.data.clickInstallAd = !0));
                    const s = {
                      from_module: "红包海报页",
                      ad_format: "custom" === e ? "原生模板" : "原生自渲染",
                      ad_id: i.adUnitId,
                      poster_click_pos: a,
                      poster_pos: this.showPos,
                      ad_num: this.showAdList.filter((t) => !!t).length,
                      adObj: i.adObj,
                      ad_type: t,
                    };
                    (this.$app.$tda.track("ad_click", s),
                      this.$app.reportActionClick());
                  }, 2e3);
                },
                adShow(t) {
                  (this.$app.$commonUtil.log("adShow: ", t),
                    this.adLoadedNum++);
                  const e = {
                    from_module: "红包海报页",
                    ad_format: 0 === t.type ? "原生模板" : "原生自渲染",
                    ad_id: t.adUnitId,
                    poster_pos: this.showPos,
                    adObj: t.adObj,
                  };
                  (this.$app.$tda.track("ad_show", e), (t.key.adLoading = !1));
                },
                closeAd(t) {
                  2 === t && (this.isShowCenterAd = !1);
                },
                loadAd() {
                  p.default.preloadAd({
                    adUnitId: this.adUnitId,
                    adCount: 1,
                    type: "native",
                    success: (t) => {
                      ((this.adList = t.adList[0]),
                        console.log(JSON.stringify(t), "数据"),
                        (this.hasAdList = !0));
                    },
                    fail: function (t, e) {
                      console.log(t, e, "charles 预加载失败");
                    },
                  });
                },
                async handleNextPage() {
                  if (h) return;
                  ((h = !0),
                    setTimeout(() => {
                      h = !1;
                    }, 300),
                    (this.showAdList = []));
                  let t = d.default.chooseAd(!1);
                  (t.forEach((t) => (t.key.adLoading = !0)),
                    await this.$nextTick(),
                    setTimeout(() => {
                      0 === t.length || this.showPos >= 4
                        ? (this.posterOver(), (this.showLoading = !1))
                        : (t.forEach((t) => (t.key.adLoading = !0)),
                          (this.showAdList = t),
                          (this.showLoading = !1),
                          this.showPos++,
                          (this.$app.$def.data.showPos = this.showPos),
                          (this.isShowCenterAd = !0),
                          this.showPos >= 4 &&
                            (this.$app.$def.data.haulback.count = 0),
                          d.default.nextPage());
                    }, 500));
                },
                closeLoadNativeAd() {
                  this.loadNativeAd = !1;
                },
                posterOver() {
                  (0 === this.showPos &&
                    this.$app.$tda.track("page_show", {
                      from_module: "红包海报页",
                      poster_pos: this.showPos,
                      ad_num: 0,
                    }),
                    (this.showAdList = []),
                    "baidu" === this.$app.$def.data.posterOverTo
                      ? n.default.replace({ uri: "/BdInfo" })
                      : (this.loadNativeAd = !0),
                    (this.showTgPoster = !1),
                    (this.$app.$def.data.haulback.count = 0));
                },
                existFullScreen() {
                  this.$page.exitFullscreen();
                },
              };
              e.default = u;
              const f = e.default || t.exports,
                g = ["public", "protected", "private"];
              if (
                f.data &&
                g.some(function (t) {
                  return f[t];
                })
              )
                throw new Error(
                  '页面VM对象中的属性data不可与"' +
                    g.join(",") +
                    '"同时存在，请使用private替换data名称',
                );
              f.data ||
                ((f.data = {}),
                (f._descriptor = {}),
                g.forEach(function (t) {
                  const e = typeof f[t];
                  if ("object" === e) {
                    f.data = Object.assign(f.data, f[t]);
                    for (const e in f[t]) f._descriptor[e] = { access: t };
                  } else
                    "function" === e &&
                      console.warn(
                        "页面VM对象中的属性" + t + "的值不能是函数，请使用对象",
                      );
                }));
            };
          },
          6966: (t) => {
            t.exports = function (t, e, i) {
              "use strict";
              (Object.defineProperty(e, "__esModule", { value: !0 }),
                (e.default = void 0));
              var a = o(i("@app-module/system.app")),
                s = o(i("@app-module/system.router"));
              function o(t) {
                return t && t.__esModule ? t : { default: t };
              }
              var n = {
                data: { appName: "", scaleId: 0 },
                onInit() {
                  this.appName = a.default.getInfo().name;
                },
                handleAgree() {
                  this.$emit("emitAgree");
                },
                handleDisagree() {
                  s.default.back();
                },
                scaleStart(t) {
                  this.scaleId = t;
                },
                scaleEnd() {
                  this.scaleId = 0;
                },
              };
              e.default = n;
            };
          },
          2418: (t) => {
            t.exports = function (t, e, i) {
              "use strict";
              (Object.defineProperty(e, "__esModule", { value: !0 }),
                (e.default = void 0));
              var a = r(i("@app-module/system.storage")),
                s = r(i("@app-module/system.fetch")),
                o = r(i("@app-module/system.app")),
                n = r(i("@app-module/system.router"));
              function r(t) {
                return t && t.__esModule ? t : { default: t };
              }
              var p = {
                data: () => ({
                  props: ["showHeight", "rwzs"],
                  wlDialog: !1,
                  isRight: !1,
                  afsafasf: !1,
                }),
                onInit() {
                  this.isRight = "1" === this.rwzs;
                },
                close() {
                  this.afsafasf || ((this.afsafasf = !0), this.reportData());
                },
                report() {
                  this.$emit("emitReport");
                },
                jump() {
                  this.reportData();
                },
                showWLDialog() {
                  this.reportData();
                },
                reportData() {
                  (a.default.set({ key: "black_device_user", value: "true" }),
                    this.$app.$dhh.dhh_setDangerous(!0, "投诉"));
                  let t = "";
                  this.$app.$dhh.getOaid((e) => {
                    if (((t = e), "" === t)) return void this.backW();
                    let i = o.default.getInfo().name,
                      a = `https://support.8fenyi.cn/app/comm/black?dhhAppid=1765289627893211137&oaid=${t}&brand=xiaomi&name=${i}&dev=1`;
                    s.default.fetch({
                      url: a,
                      success: (t) => {
                        this.backW();
                      },
                      fail: (t, e) => {
                        this.backW();
                      },
                    });
                  });
                },
                backW() {
                  (n.default.clear(),
                    n.default.replace({
                      uri: this.$app.$def.data.mainPage,
                      params: { ksaja: "1" },
                    }));
                },
                closeWlDialog() {
                  this.wlDialog = !1;
                },
              };
              e.default = p;
            };
          },
          1297: (t) => {
            t.exports = function (t, e, i) {
              "use strict";
              (Object.defineProperty(e, "__esModule", { value: !0 }),
                (e.default = void 0));
              var a,
                s =
                  (a = i("@app-module/service.ad")) && a.__esModule
                    ? a
                    : { default: a };
              let o;
              var n = {
                data: () => ({
                  props: ["showPos", "showDaohang"],
                  showComplaintDialog: !1,
                  screenHeight: "192px",
                  loadNativeAd: !0,
                  aT: "",
                  at: 1800,
                  fas1: "",
                  downA: "animation-name: downAnim;",
                  bannerAd: null,
                }),
                onInit() {
                  (setTimeout(() => {
                    this.fas1 = "animation-name: scaleAnim;";
                  }, 1e3),
                    this.startT());
                },
                startT() {
                  o = setInterval(() => {
                    this.at--;
                    let t = parseInt(this.at / 60),
                      e = this.at % 60;
                    (t < 10 && (t = "0" + t),
                      e < 10 && (e = "0" + e),
                      (this.aT = "00:" + t + ":" + e + " 后过期"));
                  }, 1e3);
                },
                btnAClick() {
                  this.$app.$commonUtil.showToast("活动已过期！");
                },
                handler(t) {
                  console.log("poster 00000 ", t);
                },
                clickComplaint() {
                  this.showComplaintDialog = !0;
                },
                adLoad() {
                  console.log("adLoad");
                },
                adShow() {
                  console.log("adShow");
                  let t = s.default.createBannerAd({
                    adUnitId: this.$app.$def.data.nativeAdMuBanIdList[0],
                  });
                  (this.$app.$commonUtil.log(
                    `广告  ：：：： :::::${JSON.stringify(t)}`,
                  ),
                    this.$element("ad_custom").getBoundingClientRect({
                      success: (t) => {
                        (this.$app.$commonUtil.log(
                          `广告高度 ：：：： :::::${t.height}广告宽度 ：：：： :::::${t.width}`,
                        ),
                          (this.screenHeight = parseInt(t.height) + "px"));
                      },
                    }));
                },
                adError() {
                  this.loadNativeAd = !1;
                },
                closeAd() {
                  this.loadNativeAd = !1;
                },
              };
              e.default = n;
            };
          },
          346: (t) => {
            t.exports = function (t, e, i) {
              "use strict";
              (Object.defineProperty(e, "__esModule", { value: !0 }),
                (e.default = void 0));
              var a,
                s =
                  (a = i("@app-module/service.ad")) && a.__esModule
                    ? a
                    : { default: a },
                o = {
                  data: () => ({ bannerAd: null }),
                  onInit() {
                    ((this.$app.$def.data.bannerAdver =
                      s.default.createBannerAd({
                        adUnitId: this.$app.$def.data.bannerAd,
                        style: { left: 0, top: 0, width: 1080, height: 60 },
                      })),
                      this.$app.$def.data.bannerAdver.onLoad(() => {
                        console.log("Banner广告加载成功");
                      }),
                      this.$app.$def.data.bannerAdver.onError((t) => {
                        console.log("Banner广告加载失败", t);
                      }));
                    let t = this;
                    (this.$app.$def.data.bannerAdver.onClose((e) => {
                      (console.log("Banner广告关闭", e),
                        (t.$app.$def.data.bannerAdver = null));
                    }),
                      this.$app.$def.data.bannerAdver.show());
                  },
                };
              e.default = o;
            };
          },
          7904: (t) => {
            t.exports = function (t, e, i) {
              "use strict";
              (Object.defineProperty(e, "__esModule", { value: !0 }),
                (e.default = void 0));
              var a = { data: {}, onInit() {} };
              e.default = a;
            };
          },
          6230: (t) => {
            t.exports = function (t, e, i) {
              "use strict";
              (Object.defineProperty(e, "__esModule", { value: !0 }),
                (e.default = void 0));
              var a,
                s =
                  (a = i("@app-module/system.router")) && a.__esModule
                    ? a
                    : { default: a },
                o = {
                  data: {
                    props: ["tabPos", "autoplay", "loadNativeAd"],
                    scaleId: 0,
                    swiperData: [
                      {
                        imgSrc: "/images/icon_fat_cal_poster.png",
                        title: "体脂率计算器",
                        subtitle: "计算体脂含量  帮助减肥不过度",
                      },
                      {
                        imgSrc: "/images/icon_calories_poster.png",
                        title: "热量计算器",
                        subtitle: "根据自身数据  科学计算每日热量摄入",
                      },
                      {
                        imgSrc: "/images/icon_bmi_poster.png",
                        title: "BMI计算器",
                        subtitle: "测算身体质量指数  了解自身状况",
                      },
                    ],
                    currentIdx: 0,
                    isFirst: !0,
                  },
                  onInit() {
                    this.$on("changeMainBg", this.changeMainBg);
                  },
                  onSwiperChange(t) {
                    this.isFirst
                      ? (this.isFirst = !1)
                      : ((this.currentIdx = t.index), this.changeMainBg());
                  },
                  changeMainBg(t) {
                    t
                      ? 0 === t.detail.pos &&
                        this.$emit("emitChangeBg", {
                          bgSrc: this.swiperData[this.currentIdx].imgSrc,
                        })
                      : this.$emit("emitChangeBg", {
                          bgSrc: this.swiperData[this.currentIdx].imgSrc,
                        });
                  },
                  handleBack() {
                    s.default.back();
                  },
                  handleOpen() {
                    if (!this.$app.$commonUtil.isFastClick())
                      switch (this.currentIdx) {
                        case 0:
                          s.default.push({ uri: "/fat_rate" });
                          break;
                        case 1:
                          s.default.push({ uri: "/calories" });
                          break;
                        case 2:
                          s.default.push({ uri: "/bmi" });
                      }
                  },
                  scaleStart(t) {
                    this.scaleId = t;
                  },
                  scaleEnd() {
                    this.scaleId = 0;
                  },
                  adShow() {
                    const t = {
                      from_module: "应用首页",
                      ad_id: this.$app.$def.data.nativeAdMuBanIdList[0],
                      ad_format: "原生模板",
                    };
                    this.$app.$tda.track("ad_show", t);
                  },
                  adError(t, e) {
                    const i = {
                      from_module: "应用首页",
                      ad_id: this.$app.$def.data.nativeAdMuBanIdList[0],
                      ad_format: "原生模板",
                      error_info: e.errMsg,
                    };
                    (this.$app.$tda.track("ad_error", i),
                      this.$emit("emitClose"));
                  },
                  adClick(t) {
                    const e = {
                      from_module: "应用首页",
                      ad_id: this.$app.$def.data.nativeAdMuBanIdList[0],
                      ad_format: "原生模板",
                      ad_num: 1,
                    };
                    this.$app.$tda.track("ad_click", e);
                  },
                  closeAd() {
                    this.$emit("emitClose");
                  },
                };
              e.default = o;
            };
          },
          5065: (t) => {
            t.exports = function (t, e, i) {
              "use strict";
              (Object.defineProperty(e, "__esModule", { value: !0 }),
                (e.default = void 0));
              var a,
                s =
                  (a = i("@app-module/system.router")) && a.__esModule
                    ? a
                    : { default: a },
                o = {
                  data: {
                    props: ["tabPos", "autoplay"],
                    scaleId: 0,
                    swiperData: [
                      {
                        imgSrc: "/images/icon_physiological_poster.png",
                        title: "生理期计算器",
                        subtitle: "算好生理期  避免出行尴尬",
                      },
                      {
                        imgSrc: "/images/icon_ovulation_ppster.png",
                        title: "排卵期计算器",
                        subtitle: "智能推算排卵日  科学了解怀孕几率",
                      },
                      {
                        imgSrc: "/images/icon_childbirth_poster.png",
                        title: "预产期计算器",
                        subtitle: "清楚预产期  做好生产准备",
                      },
                    ],
                    currentIdx: 0,
                    autoplay: !1,
                    isFirst: !0,
                  },
                  onInit() {
                    this.$on("changeMainBg", this.changeMainBg);
                  },
                  onSwiperChange(t) {
                    this.isFirst
                      ? (this.isFirst = !1)
                      : ((this.currentIdx = t.index), this.changeMainBg());
                  },
                  changeMainBg(t) {
                    t
                      ? 1 === t.detail.pos &&
                        this.$emit("emitChangeBg", {
                          bgSrc: this.swiperData[this.currentIdx].imgSrc,
                        })
                      : this.$emit("emitChangeBg", {
                          bgSrc: this.swiperData[this.currentIdx].imgSrc,
                        });
                  },
                  handleBack() {
                    s.default.back();
                  },
                  handleOpen() {
                    if (!this.$app.$commonUtil.isFastClick())
                      switch (this.currentIdx) {
                        case 0:
                          s.default.push({ uri: "/menstrual_period" });
                          break;
                        case 1:
                          s.default.push({ uri: "/ovulation" });
                          break;
                        case 2:
                          s.default.push({ uri: "/childbirth" });
                      }
                  },
                  scaleStart(t) {
                    this.scaleId = t;
                  },
                  scaleEnd() {
                    this.scaleId = 0;
                  },
                };
              e.default = o;
            };
          },
          7272: (t) => {
            t.exports = function (t, e, i) {
              "use strict";
              (Object.defineProperty(e, "__esModule", { value: !0 }),
                (e.default = void 0));
              var a = o(i("@app-module/system.router")),
                s = o(i("@app-module/system.storage"));
              function o(t) {
                return t && t.__esModule ? t : { default: t };
              }
              var n = {
                data: {
                  props: ["tabPos", "autoplay"],
                  scaleId: 0,
                  swiperData: [
                    {
                      imgSrc: "/images/icon_kids_height_poster.png",
                      title: "儿童身高预测",
                      subtitle: "预测宝宝未来身高",
                    },
                    {
                      imgSrc: "/images/icon_kids_record_poster.png",
                      title: "宝贝档案",
                      subtitle: "记录宝贝信息  留存宝贝成长时刻",
                    },
                  ],
                  currentIdx: 0,
                  autoplay: !1,
                  isFirst: !0,
                },
                onInit() {
                  this.$on("changeMainBg", this.changeMainBg);
                },
                onSwiperChange(t) {
                  this.isFirst
                    ? (this.isFirst = !1)
                    : ((this.currentIdx = t.index), this.changeMainBg());
                },
                changeMainBg(t) {
                  t
                    ? 2 === t.detail.pos &&
                      this.$emit("emitChangeBg", {
                        bgSrc: this.swiperData[this.currentIdx].imgSrc,
                      })
                    : this.$emit("emitChangeBg", {
                        bgSrc: this.swiperData[this.currentIdx].imgSrc,
                      });
                },
                handleBack() {
                  a.default.back();
                },
                handleOpen() {
                  if (!this.$app.$commonUtil.isFastClick())
                    switch (this.currentIdx) {
                      case 0:
                        a.default.push({ uri: "/baby_height" });
                        break;
                      case 1:
                        s.default.get({
                          key: "all_baby_data",
                          success: (t) => {
                            t && "[]" !== t
                              ? a.default.push({ uri: "/baby_record" })
                              : a.default.push({ uri: "/baby_record_add" });
                          },
                        });
                    }
                },
                scaleStart(t) {
                  this.scaleId = t;
                },
                scaleEnd() {
                  this.scaleId = 0;
                },
              };
              e.default = n;
            };
          },
          5678: (t) => {
            t.exports = {
              ".container": { flexDirection: "column", flex: 1, width: "100%" },
              ".tab_text": { fontSize: "13px", fontWeight: "bold" },
              ".tab": {
                backgroundColor: "#ffffff",
                width: "375px",
                height: "70px",
              },
              ".tab_img": {
                width: "36px",
                height: "36px",
                backgroundRepeat: "no-repeat",
                backgroundSize: "100%",
              },
              ".btn_complaint": {
                position: "absolute",
                width: "67px",
                height: "33px",
                marginTop: "15px",
                left: "16px",
                fontSize: "13px",
                fontWeight: "bold",
                color: "#FFFFFF",
                textAlign: "right",
                paddingRight: "8px",
                backgroundImage: "/images/icon_complaint_w_bg.png",
                backgroundRepeat: "no-repeat",
                backgroundSize: "100%",
                transform: '{"scaleX":1.2,"scaleY":1.2,"scaleZ":1.2}',
              },
              ".poster": {
                position: "absolute",
                left: "0px",
                top: "0px",
                width: "100%",
                height: "100%",
              },
              ".circleAnimal": {
                animationDuration: "2000ms",
                animationIterationCount: -1,
                animationTimingFunction: "linear",
                animationName: "roateAnim",
              },
              "@KEYFRAMES": {
                roateAnim: [
                  { transform: '{"rotate":"0deg"}', time: 0 },
                  { transform: '{"rotate":"360deg"}', time: 100 },
                ],
              },
              ".ad-container": { position: "absolute", width: "100%" },
              ".loading0": { top: "0px", left: "0px" },
              ".loading1": { left: "0px", bottom: "0px", width: "50%" },
              ".loading2": { right: "0px", bottom: "0px", width: "50%" },
              ".loaded0": { top: "0px" },
              ".loaded1": { top: "250px" },
              ".loaded2": { top: "500px" },
              ".ad-native": {
                backgroundColor: "rgb(240,240,240)",
                marginTop: "10px",
                marginRight: "10px",
                marginBottom: "10px",
                marginLeft: "10px",
                width: "100%",
                flexDirection: "column",
                flexWrap: "wrap",
                height: "100%",
              },
              ".ad_top": { width: "100%", alignItems: "center" },
              ".ad_title": {
                fontSize: "16px",
                color: "#000000",
                marginTop: "8px",
                marginBottom: "2px",
                marginLeft: "10px",
                marginRight: "10px",
                flex: 1,
              },
              ".ad-image": {
                width: "100%",
                height: "120px",
                flexDirection: "column",
                alignContent: "center",
              },
              ".ad_bottom": { width: "100%", flex: 1, alignItems: "center" },
              ".ad_icon": {
                width: "48px",
                height: "48px",
                marginLeft: "16px",
                objectFit: "contain",
              },
              ".ad_appName": {
                fontSize: "12px",
                color: "#000000",
                marginLeft: "6px",
              },
              ".ad_element": {
                fontSize: "11px",
                color: "#666666",
                marginLeft: "6px",
              },
              ".ad_btn": {
                width: "100%",
                height: "100%",
                backgroundColor: "#00bfff",
                borderRadius: "8px",
                marginRight: "16px",
                marginLeft: "6px",
              },
              ".ad_btn_text": {
                width: "100%",
                textAlign: "center",
                color: "#ffffff",
                fontSize: "14px",
              },
              ".nativeAdContainer": {
                flexDirection: "column",
                width: "331px",
                height: "192px",
                marginLeft: "22px",
                backgroundColor: "#00ffff",
              },
              ".home_bg": {
                position: "absolute",
                width: "100%",
                height: "100%",
                objectFit: "cover",
                filter: '{"blur":"2px"}',
              },
              ".container_2": {
                width: "100%",
                height: "100%",
                flexDirection: "column",
                backgroundColor: "rgba(0,0,0,0.75)",
              },
              ".top_container": {
                height: "48px",
                marginTop: "34px",
                alignItems: "center",
              },
              ".setting_img": {
                width: "30px",
                paddingTop: "5px",
                paddingRight: "5px",
                paddingBottom: "5px",
                paddingLeft: "5px",
                objectFit: "contain",
                marginLeft: "15px",
              },
              ".title_img": {
                width: "95px",
                marginLeft: "95px",
                objectFit: "contain",
              },
              ".tab_item": { fontSize: "16px", fontWeight: "bold" },
            };
          },
          3062: (t) => {
            t.exports = {
              ".math": {
                position: "absolute",
                width: "100%",
                height: "100%",
                flexDirection: "column",
                justifyContent: "center",
                alignItems: "center",
                backgroundColor: "rgba(0,0,0,0.6)",
              },
              ".pop-up-view": {
                width: "315px",
                height: "410px",
                backgroundColor: "#ffffff",
                borderRadius: "8px",
                alignItems: "center",
                justifyContent: "center",
                flexDirection: "column",
              },
              ".pop-up-view-title": {
                fontSize: "24px",
                fontFamily: "Helvetica",
                color: "#000000",
              },
              ".pop-up-view-content": {
                width: "311px",
                flexDirection: "column",
                marginTop: "32px",
              },
              ".content_text": {
                fontSize: "16px",
                fontWeight: "400",
                color: "#666666",
              },
              ".pop-up-view-agree": {
                backgroundColor: "#00a938",
                width: "251px",
                height: "41px",
                fontSize: "15px",
                fontFamily: "Helvetica",
                color: "#ffffff",
                lineHeight: "41px",
                textAlign: "center",
                marginTop: "32px",
              },
              ".pop-up-view-unAgree": {
                width: "251px",
                height: "42px",
                fontSize: "15px",
                fontFamily: "Helvetica",
                color: "#999999",
                lineHeight: "42px",
                textAlign: "center",
              },
            };
          },
          3117: (t) => {
            t.exports = {
              ".math": {
                position: "absolute",
                width: "100%",
                height: "100%",
                flexDirection: "column",
                backgroundColor: "rgba(0,0,0,0.7)",
              },
              ".cl_view": {
                position: "absolute",
                marginLeft: "22px",
                width: "310px",
                height: "236px",
                backgroundImage: "/images/icon_complaint_view_bg.png",
                backgroundRepeat: "no-repeat",
                backgroundSize: "100%",
                flexDirection: "column",
              },
              ".cl_view_right": {
                position: "absolute",
                marginLeft: "60px",
                width: "310px",
                height: "236px",
                backgroundImage: "/images/icon_complaint_view_bg.png",
                backgroundRepeat: "no-repeat",
                backgroundSize: "100%",
                flexDirection: "column",
              },
              ".cl_close": {
                position: "absolute",
                right: "0px",
                marginTop: "12px",
                width: "36px",
                height: "36px",
              },
              ".cl_content": {
                width: "212px",
                height: "60px",
                marginTop: "4px",
                alignItems: "center",
              },
              ".cl_img": {
                width: "21px",
                height: "21px",
                marginLeft: "12px",
                objectFit: "contain",
              },
              ".cl_img_right": {
                width: "16px",
                height: "16px",
                marginRight: "17px",
                objectFit: "contain",
              },
              ".cl_wl": {
                position: "absolute",
                width: "100%",
                height: "100%",
                backgroundColor: "rgba(0,0,0,0.6)",
                alignItems: "center",
                justifyContent: "center",
              },
              ".cl_wl_content": {
                position: "absolute",
                width: "275px",
                height: "245px",
                backgroundColor: "#ffffff",
                borderRadius: "4px",
                flexDirection: "column",
              },
              ".cl_wl_btn": {
                backgroundColor: "#ff02f8",
                borderRadius: "4px",
                width: "115px",
                height: "100%",
                textAlign: "center",
                color: "#ffffff",
                fontSize: "18px",
              },
            };
          },
          1020: (t) => {
            t.exports = {
              ".math": {
                position: "absolute",
                left: "0px",
                top: "0px",
                flexDirection: "column",
                justifyContent: "flex-end",
                alignItems: "center",
                width: "100%",
                height: "100%",
                backgroundColor: "#ff0030",
              },
              ".btn_complaint": {
                position: "absolute",
                width: "67px",
                height: "33px",
                top: "84.5px",
                left: "13px",
                fontSize: "13px",
                fontWeight: "bold",
                color: "#FFFFFF",
                textAlign: "right",
                paddingRight: "8px",
                backgroundImage: "/images/icon_complaint_w_bg.png",
                backgroundRepeat: "no-repeat",
                backgroundSize: "100%",
                transform: '{"scaleX":1.2,"scaleY":1.2,"scaleZ":1.2}',
              },
              ".nativeAdContainer": {
                position: "absolute",
                bottom: "200px",
                flexDirection: "column",
                width: "331px",
                height: "250px",
                marginLeft: "22px",
                backgroundColor: "#00ffff",
                opacity: 0.5,
              },
              ".text_btn_0": {
                backgroundImage: "/images/assets/icon_xb_btn_0.webp",
                backgroundRepeat: "no-repeat",
                backgroundSize: "100%",
              },
              ".text_btn_1": {
                backgroundImage: "/images/assets/icon_xb_btn_1.webp",
                backgroundRepeat: "no-repeat",
                backgroundSize: "100%",
              },
              ".text_btn_2": {
                backgroundImage: "/images/assets/icon_xb_btn_0.webp",
                backgroundRepeat: "no-repeat",
                backgroundSize: "100%",
              },
              ".text_btn_3": {
                backgroundImage: "/images/assets/icon_xb_btn_1.webp",
                backgroundRepeat: "no-repeat",
                backgroundSize: "100%",
              },
              ".text_btn_4": {
                backgroundImage: "/images/assets/icon_xb_btn_4.webp",
                backgroundRepeat: "no-repeat",
                backgroundSize: "100%",
              },
              ".c_view_0": {
                backgroundImage: "/images/assets/icon_xb_0_bg.webp",
                backgroundRepeat: "no-repeat",
                backgroundSize: "100%",
              },
              ".c_view_4": {
                backgroundImage: "/images/assets/icon_close_ts.webp",
                backgroundRepeat: "no-repeat",
                backgroundSize: "contain",
                backgroundPosition: "bottom",
              },
              ".page_text_1": {
                marginTop: "37px",
                color: "#333333",
                fontSize: "24px",
                fontWeight: "bold",
              },
              ".page_div_3": { height: "80px", alignItems: "center" },
              ".page_text_3": {
                fontWeight: "bold",
                fontSize: "56px",
                color: "#E91C00",
              },
              ".page_text_4": {
                fontWeight: "bold",
                fontSize: "16px",
                color: "#E91C00",
                marginTop: "42px",
                marginLeft: "5px",
              },
              "@KEYFRAMES": {
                scaleAnim: [
                  {
                    transform: '{"scaleX":0.8,"scaleY":0.8,"scaleZ":0.8}',
                    time: 0,
                  },
                  {
                    transform: '{"scaleX":1.2,"scaleY":1.2,"scaleZ":1.2}',
                    time: 50,
                  },
                  {
                    transform: '{"scaleX":0.8,"scaleY":0.8,"scaleZ":0.8}',
                    time: 100,
                  },
                ],
                downAnim: [
                  { transform: '{"translateY":"-100px"}', time: 0 },
                  { transform: '{"translateY":"400px"}', time: 100 },
                ],
              },
              ".xwla": {
                width: "164px",
                height: "214px",
                left: "122px",
                marginTop: "10px",
                position: "absolute",
                animationDuration: "6000ms",
                animationIterationCount: -1,
                animationTimingFunction: "ease-in",
                transform: '{"translateY":"-100px"}',
              },
              ".yh_0": {
                position: "absolute",
                width: "148px",
                height: "142px",
                right: "10px",
                top: "14px",
                animationDuration: "1200ms",
                animationIterationCount: -1,
                animationTimingFunction: "ease-in",
              },
              ".yh_1": {
                position: "absolute",
                width: "45px",
                height: "43px",
                right: "0px",
                top: "105px",
                animationDuration: "1200ms",
                animationIterationCount: -1,
                animationTimingFunction: "ease-in",
              },
              ".yh_2": {
                position: "absolute",
                width: "96px",
                height: "92px",
                left: "27px",
                top: "150px",
                animationDuration: "1200ms",
                animationIterationCount: -1,
                animationTimingFunction: "ease-in",
              },
              ".tips_bottom": {
                position: "absolute",
                height: "29px",
                width: "100%",
                bottom: "68px",
                backgroundColor: "#E91C00",
                textAlign: "center",
                color: "#FFF100",
                fontSize: "16px",
                fontWeight: "bold",
              },
              ".jiaonang": {
                position: "absolute",
                top: "87px",
                right: "15px",
                alignItems: "center",
                width: "80px",
                height: "30px",
                marginRight: "21px",
                backgroundColor: "rgba(0,0,0,0.2)",
                textAlign: "center",
                lineHeight: "30px",
                color: "#1d1d1d",
                fontSize: "18px",
                borderRadius: "10px",
              },
              ".op": {
                justifyContent: "center",
                alignItems: "center",
                flex: 1,
                height: "100%",
              },
              ".op_close": {
                justifyContent: "center",
                alignItems: "center",
                width: "18px",
                height: "18px",
                borderTopWidth: "1px",
                borderRightWidth: "1px",
                borderBottomWidth: "1px",
                borderLeftWidth: "1px",
                borderStyle: "solid",
                borderTopColor: "#ffffff",
                borderRightColor: "#ffffff",
                borderBottomColor: "#ffffff",
                borderLeftColor: "#ffffff",
                borderRadius: "50%",
              },
              ".op_line": {
                width: "10px",
                height: "1px",
                backgroundColor: "#ffffff",
              },
              ".op_spot": {
                width: "2.5px",
                height: "2.5px",
                backgroundColor: "#ffffff",
                borderRadius: "50%",
              },
              ".op_spot_center": {
                marginTop: "0px",
                marginRight: "2.5px",
                marginBottom: "0px",
                marginLeft: "2.5px",
              },
              ".or": {
                width: "0.5px",
                height: "18px",
                backgroundColor: "#ffffff",
              },
              ".daohang": {
                position: "absolute",
                bottom: "0px",
                left: "0px",
                justifyContent: "center",
                alignItems: "center",
                width: "375px",
                height: "45px",
                backgroundColor: "rgba(0,0,0,0.2)",
              },
              ".daohang_home": {
                width: "11px",
                height: "11px",
                marginTop: "0px",
                marginRight: "74px",
                marginBottom: "0px",
                marginLeft: "74px",
                borderTopWidth: "1px",
                borderRightWidth: "1px",
                borderBottomWidth: "1px",
                borderLeftWidth: "1px",
                borderStyle: "solid",
                borderTopColor: "#ffffff",
                borderRightColor: "#ffffff",
                borderBottomColor: "#ffffff",
                borderLeftColor: "#ffffff",
                borderRadius: "3px",
              },
              ".daohang_1": {
                alignItems: "center",
                width: "10px",
                height: "10px",
                borderTopWidth: "1px",
                borderTopStyle: "solid",
                borderTopColor: "#ffffff",
                borderBottomWidth: "1px",
                borderBottomStyle: "solid",
                borderBottomColor: "#ffffff",
              },
              ".daohang_1_center": {
                width: "10px",
                height: "1px",
                backgroundColor: "#ffffff",
              },
              ".daohang_back": {
                width: "7.07px",
                height: "7.07px",
                borderTopWidth: "1px",
                borderTopStyle: "solid",
                borderTopColor: "#ffffff",
                borderLeftWidth: "1px",
                borderLeftStyle: "solid",
                borderLeftColor: "#ffffff",
                transform: '{"rotate":"-45deg"}',
              },
            };
          },
          9393: (t) => {
            t.exports = {
              ".head": {
                justifyContent: "flex-end",
                width: "100%",
                height: "142px",
                backgroundColor: "#ffffff",
              },
              ".icon_xb_close": {
                width: "64px",
                height: "68px",
                marginRight: "21px",
                backgroundImage: "/images/assets/icon_xb_close.png",
                backgroundSize: "100% 100%",
              },
            };
          },
          488: (t) => {
            t.exports = {
              ".math": {
                position: "absolute",
                width: "100%",
                height: "100%",
                flexDirection: "column",
                alignItems: "center",
                backgroundColor: "rgba(0,0,0,0.05)",
              },
              ".logo": { width: "120px", height: "120px", marginTop: "180px" },
            };
          },
          8528: (t) => {
            t.exports = {
              ".container": { flexDirection: "column" },
              ".swiper": {
                flex: 1,
                marginTop: "40px",
                flexDirection: "column",
              },
              ".item_container": {
                width: "100%",
                flexDirection: "column",
                alignItems: "center",
              },
              ".item_img": { flex: 1, objectFit: "contain" },
              ".item_title": {
                fontSize: "28px",
                fontWeight: "bold",
                color: "#FFFFFF",
                marginTop: "25px",
              },
              ".item_subtitle": {
                fontSize: "16px",
                color: "rgba(255,255,255,0.5)",
                marginTop: "16px",
                marginBottom: "25px",
              },
              ".btn_open": {
                width: "240px",
                height: "48px",
                marginBottom: "40px",
                marginLeft: "68px",
                backgroundColor: "#4a68e2",
                borderRadius: "24px",
                textAlign: "center",
                fontWeight: "bold",
                fontSize: "20px",
                color: "#FFFFFF",
              },
              ".nativeAdContainer": {
                marginTop: "18px",
                width: "331px",
                height: "197px",
                marginLeft: "22px",
                flexDirection: "column",
              },
            };
          },
          9611: (t) => {
            t.exports = {
              ".container": { flexDirection: "column" },
              ".swiper": {
                flex: 1,
                marginTop: "40px",
                flexDirection: "column",
              },
              ".item_container": {
                width: "100%",
                flexDirection: "column",
                alignItems: "center",
              },
              ".item_img": { flex: 1, objectFit: "contain" },
              ".item_title": {
                fontSize: "28px",
                fontWeight: "bold",
                color: "#FFFFFF",
                marginTop: "25px",
              },
              ".item_subtitle": {
                fontSize: "16px",
                color: "rgba(255,255,255,0.5)",
                marginTop: "16px",
                marginBottom: "25px",
              },
              ".btn_open": {
                width: "240px",
                height: "48px",
                marginBottom: "40px",
                marginLeft: "68px",
                backgroundColor: "#4A68E2",
                borderRadius: "24px",
                textAlign: "center",
                fontWeight: "bold",
                fontSize: "20px",
                color: "#FFFFFF",
              },
            };
          },
          3548: (t) => {
            t.exports = {
              ".container": { flexDirection: "column" },
              ".swiper": {
                flex: 1,
                marginTop: "40px",
                flexDirection: "column",
              },
              ".item_container": {
                width: "100%",
                flexDirection: "column",
                alignItems: "center",
              },
              ".item_img": { flex: 1, objectFit: "contain" },
              ".item_title": {
                fontSize: "28px",
                fontWeight: "bold",
                color: "#FFFFFF",
                marginTop: "25px",
              },
              ".item_subtitle": {
                fontSize: "16px",
                color: "rgba(255,255,255,0.5)",
                marginTop: "16px",
                marginBottom: "25px",
              },
              ".btn_open": {
                width: "240px",
                height: "48px",
                marginBottom: "40px",
                marginLeft: "68px",
                backgroundColor: "#4A68E2",
                borderRadius: "24px",
                textAlign: "center",
                fontWeight: "bold",
                fontSize: "20px",
                color: "#FFFFFF",
              },
            };
          },
          6203: (t) => {
            t.exports = {
              type: "stack",
              attr: { id: "stack" },
              id: "stack",
              style: {
                width: "100%",
                height: "100%",
                display: "flex",
                flexDirection: "column",
                alignItems: "center",
              },
              children: [
                {
                  type: "div",
                  attr: {},
                  classList: ["container"],
                  children: [
                    {
                      type: "image",
                      attr: {
                        src: function () {
                          return this.bgSrc;
                        },
                      },
                      classList: ["home_bg"],
                    },
                    {
                      type: "div",
                      attr: {},
                      classList: ["container_2"],
                      children: [
                        {
                          type: "div",
                          attr: {},
                          classList: ["top_container"],
                          children: [
                            {
                              type: "image",
                              attr: { src: "/images/icon_setting.png" },
                              classList: ["setting_img"],
                              events: {
                                click: function (t) {
                                  return this.handleSetting(t);
                                },
                              },
                            },
                            {
                              type: "image",
                              attr: { src: "/images/icon_home_title_txt.png" },
                              classList: ["title_img"],
                            },
                          ],
                        },
                        {
                          type: "tabs",
                          attr: {
                            index: function () {
                              return this.tabPos;
                            },
                          },
                          events: {
                            change: function (t) {
                              return this.changeTab(t);
                            },
                          },
                          shown: function () {
                            return !this.showTips && !this.showSplashUi;
                          },
                          children: [
                            {
                              type: "tab-bar",
                              attr: {},
                              children: [
                                {
                                  type: "text",
                                  attr: {
                                    value: function () {
                                      return this.$item.txt;
                                    },
                                  },
                                  classList: ["tab_item"],
                                  repeat: function () {
                                    return this.tabList;
                                  },
                                  style: {
                                    color: function () {
                                      return this.$idx === this.tabPos
                                        ? "white"
                                        : "rgba(255, 255, 255, 0.5)";
                                    },
                                  },
                                },
                              ],
                            },
                            {
                              type: "tab-content",
                              attr: { scrollable: "false" },
                              children: [
                                {
                                  type: "tab_calories",
                                  attr: {
                                    tabPos: function () {
                                      return this.tabPos;
                                    },
                                    autoplay: function () {
                                      return this.autoPlay[0];
                                    },
                                    loadNativeAd: function () {
                                      return this.loadNativeAd;
                                    },
                                  },
                                  events: {
                                    "emit-close": "closeLoadNativeAd",
                                    "emit-change-bg": function (t) {
                                      return this.emitChangeBg(t);
                                    },
                                  },
                                },
                                {
                                  type: "tab_female_health",
                                  attr: {
                                    tabPos: function () {
                                      return this.tabPos;
                                    },
                                    autoplay: function () {
                                      return this.autoPlay[1];
                                    },
                                  },
                                  events: {
                                    "emit-change-bg": function (t) {
                                      return this.emitChangeBg(t);
                                    },
                                  },
                                },
                                {
                                  type: "tab_kids",
                                  attr: {
                                    tabPos: function () {
                                      return this.tabPos;
                                    },
                                    autoplay: function () {
                                      return this.autoPlay[2];
                                    },
                                  },
                                  events: {
                                    "emit-change-bg": function (t) {
                                      return this.emitChangeBg(t);
                                    },
                                  },
                                },
                              ],
                            },
                          ],
                        },
                      ],
                    },
                    {
                      type: "div",
                      attr: {},
                      classList: ["poster"],
                      shown: function () {
                        return this.showTgPoster;
                      },
                      children: [
                        {
                          type: "poster0",
                          attr: {
                            showPos: function () {
                              return this.showPos;
                            },
                            showDaohang: function () {
                              return 3 === this.showAdList.length;
                            },
                          },
                          shown: function () {
                            return 0 == this.vPos;
                          },
                        },
                      ],
                    },
                    {
                      type: "div",
                      attr: {},
                      shown: function () {
                        return this.banClick || this.showLoading;
                      },
                      style: {
                        position: "absolute",
                        width: "100%",
                        height: "100%",
                        alignItems: "center",
                        justifyContent: "center",
                        flexDirection: "column",
                        backgroundColor: "rgba(0,0,0,0.6)",
                      },
                      children: [
                        {
                          type: "image",
                          attr: { src: "/images/assets/icon_circle.png" },
                          shown: function () {
                            return this.showLoading;
                          },
                          classList: ["circleAnimal"],
                          style: { width: "30px", height: "30px" },
                        },
                        {
                          type: "text",
                          attr: { value: "加载中..." },
                          shown: function () {
                            return this.showLoading;
                          },
                          style: {
                            color: "#ffffff",
                            fontSize: "18px",
                            marginTop: "22px",
                          },
                        },
                      ],
                    },
                    {
                      type: "block",
                      attr: {},
                      shown: function () {
                        return this.showAdList.length && this.showTgPoster;
                      },
                      repeat: function () {
                        return this.showAdList.slice(0, 3);
                      },
                      children: [
                        {
                          type: "div",
                          attr: {},
                          shown: function () {
                            return (
                              this.$item &&
                              (2 !== this.$idx || this.isShowCenterAd)
                            );
                          },
                          style: function () {
                            return this.getAdStyle(
                              this.$idx,
                              this.$item.key.adLoading,
                            );
                          },
                          children: [
                            {
                              type: "div",
                              attr: {},
                              shown: function () {
                                return 0 === this.$item.type;
                              },
                              style: { width: "100%", height: "100%" },
                              children: [
                                {
                                  type: "ad-custom",
                                  attr: {
                                    id: "ad_custom",
                                    adunitid: function () {
                                      return this.$item.adUnitId;
                                    },
                                  },
                                  id: "ad_custom",
                                  style: { width: "100%", height: "100%" },
                                  events: {
                                    load: "adLoad",
                                    error: function (t) {
                                      return this.adError(
                                        this.err,
                                        t,
                                        this.$item,
                                      );
                                    },
                                    click: function (t) {
                                      return this.adClick(
                                        this.$idx,
                                        "custom",
                                        this.$item,
                                        t,
                                      );
                                    },
                                    close: function (t) {
                                      return this.closeAd(this.$idx, t);
                                    },
                                    show: function (t) {
                                      return this.adShow(this.$item, t);
                                    },
                                  },
                                },
                              ],
                            },
                            {
                              type: "ad",
                              attr: {
                                adid: function () {
                                  return this.$item.adObj.adId;
                                },
                                type: "native",
                                show: function () {
                                  return !!this.$item.adObj.adId;
                                },
                              },
                              shown: function () {
                                return (
                                  1 === this.$item.type &&
                                  !(0 === this.$item.type)
                                );
                              },
                              style: function () {
                                return this.showedNativeTopStyle;
                              },
                              events: {
                                adshow: function (t) {
                                  return this.adShow(this.$item, t);
                                },
                                adclick: function (t) {
                                  return this.adClick(
                                    this.$idx,
                                    "native",
                                    this.$item,
                                    t,
                                  );
                                },
                                error: function (t) {
                                  return this.adError(this.err, t, this.$item);
                                },
                                adclose: function (t) {
                                  return this.closeAd(this.$idx, t);
                                },
                              },
                              children: [
                                {
                                  type: "div",
                                  attr: {},
                                  style: {
                                    flexDirection: "column",
                                    width: "100%",
                                    height: "100%",
                                  },
                                  classList: ["ad-native"],
                                  children: [
                                    {
                                      type: "ad-clickable-area",
                                      attr: {},
                                      classList: ["ad_top"],
                                      shown: function () {
                                        return this.$item.key.adLoading;
                                      },
                                      children: [
                                        {
                                          type: "text",
                                          attr: {
                                            value: function () {
                                              return this.$item.adObj.title
                                                ? this.$item.adObj.title
                                                : this.$item.adObj.desc;
                                            },
                                          },
                                          classList: ["ad_title"],
                                        },
                                      ],
                                    },
                                    {
                                      type: "ad-clickable-area",
                                      attr: {},
                                      classList: ["ad-image"],
                                      shown: function () {
                                        return this.$item.key.adLoading;
                                      },
                                      children: [
                                        {
                                          type: "image",
                                          attr: {
                                            src: function () {
                                              return this.$item.adObj
                                                .imgUrlList[0];
                                            },
                                          },
                                          shown: function () {
                                            return (
                                              4 !==
                                                this.$item.adObj.creativeType &&
                                              this.$item.adObj.imgUrlList &&
                                              this.$item.adObj.imgUrlList[0]
                                            );
                                          },
                                        },
                                        {
                                          type: "image",
                                          attr: {
                                            src: function () {
                                              return (
                                                this.$item.adObj.icon ||
                                                this.$item.adObj.iconlogoUrl
                                              );
                                            },
                                          },
                                          shown: function () {
                                            return !(
                                              4 !==
                                                this.$item.adObj.creativeType &&
                                              this.$item.adObj.imgUrlList &&
                                              this.$item.adObj.imgUrlList[0]
                                            );
                                          },
                                        },
                                      ],
                                    },
                                    {
                                      type: "div",
                                      attr: {},
                                      classList: ["ad_bottom"],
                                      children: [
                                        {
                                          type: "div",
                                          attr: {},
                                          style: {
                                            flexDirection: "column",
                                            flex: 1,
                                          },
                                          shown: function () {
                                            return this.$item.key.adLoading;
                                          },
                                          children: [
                                            {
                                              type: "div",
                                              attr: {},
                                              children: [
                                                {
                                                  type: "text",
                                                  attr: {
                                                    value: function () {
                                                      return this.$item.adObj
                                                        .appInfo.appName;
                                                    },
                                                  },
                                                  shown: function () {
                                                    return this.$item.adObj
                                                      .appInfo?.appName;
                                                  },
                                                  classList: ["ad_appName"],
                                                },
                                                {
                                                  type: "text",
                                                  attr: {
                                                    value: function () {
                                                      return (
                                                        "版本 " +
                                                        this.$item.adObj.appInfo
                                                          .appVersion
                                                      );
                                                    },
                                                  },
                                                  shown: function () {
                                                    return this.$item.adObj
                                                      .appInfo?.appVersion;
                                                  },
                                                  classList: ["ad_element"],
                                                },
                                              ],
                                            },
                                            {
                                              type: "div",
                                              attr: {},
                                              children: [
                                                {
                                                  type: "text",
                                                  attr: { value: "介绍" },
                                                  classList: ["ad_element"],
                                                },
                                                {
                                                  type: "text",
                                                  attr: { value: "隐私" },
                                                  shown: function () {
                                                    return this.$item.adObj
                                                      .appInfo?.privacyUrl;
                                                  },
                                                  classList: ["ad_element"],
                                                },
                                                {
                                                  type: "text",
                                                  attr: { value: "权限" },
                                                  shown: function () {
                                                    return this.$item.adObj
                                                      .appInfo?.permissionUrl;
                                                  },
                                                  classList: ["ad_element"],
                                                },
                                              ],
                                            },
                                            {
                                              type: "text",
                                              attr: {
                                                value: function () {
                                                  return this.$item.adObj
                                                    .appInfo.developer;
                                                },
                                              },
                                              shown: function () {
                                                return this.$item.adObj.appInfo
                                                  ?.developer;
                                              },
                                              classList: ["ad_element"],
                                            },
                                          ],
                                        },
                                        {
                                          type: "ad-clickable-area",
                                          attr: {},
                                          classList: ["ad_btn"],
                                          children: [
                                            {
                                              type: "text",
                                              attr: {
                                                value: function () {
                                                  return this.$item.adObj
                                                    .clickBtnTxt;
                                                },
                                              },
                                              classList: ["ad_btn_text"],
                                            },
                                          ],
                                        },
                                      ],
                                    },
                                  ],
                                },
                              ],
                            },
                          ],
                        },
                      ],
                    },
                    {
                      type: "text",
                      attr: { value: "投诉" },
                      shown: function () {
                        return this.isTgUser;
                      },
                      classList: ["btn_complaint"],
                      events: {
                        click: function (t) {
                          return this.clickComplaint(t);
                        },
                        longpress: "existFullScreen",
                      },
                    },
                    {
                      type: "complaint_dialog",
                      attr: { showHeight: "139" },
                      shown: function () {
                        return this.showComplaintDialog;
                      },
                      events: {
                        "emit-close": function (t) {
                          return this.closeComplaint(0, t);
                        },
                        "emit-jump": "handleComplaint",
                        "emit-report": function (t) {
                          return this.closeComplaint(1, t);
                        },
                      },
                    },
                    {
                      type: "agreement_dialog",
                      attr: {},
                      shown: function () {
                        return this.showTips;
                      },
                      events: { "emit-agree": "agreeIntoApp" },
                    },
                    {
                      type: "div",
                      attr: {},
                      shown: function () {
                        return this.showSplashUi;
                      },
                      style: {
                        position: "absolute",
                        width: "100%",
                        height: "100%",
                        backgroundColor: "#f8f9fa",
                      },
                    },
                    {
                      type: "splash_dialog",
                      attr: {},
                      shown: function () {
                        return this.showSplashUi;
                      },
                    },
                  ],
                },
              ],
            };
          },
          7163: (t) => {
            t.exports = {
              type: "div",
              attr: {},
              classList: ["math"],
              children: [
                {
                  type: "div",
                  attr: {},
                  classList: ["pop-up-view"],
                  children: [
                    {
                      type: "text",
                      attr: { value: "温馨提示" },
                      classList: ["pop-up-view-title"],
                    },
                    {
                      type: "div",
                      attr: {},
                      classList: ["pop-up-view-content"],
                      children: [
                        {
                          type: "text",
                          attr: {
                            value: function () {
                              return '感谢您使用 "' + this.appName + '"';
                            },
                          },
                          classList: ["content_text"],
                          style: { marginLeft: "32px" },
                        },
                        {
                          type: "text",
                          attr: {},
                          classList: ["content_text"],
                          style: { marginLeft: "32px", marginRight: "32px" },
                          children: [
                            {
                              type: "span",
                              attr: {
                                value:
                                  " 为了更好的保护您的个人信息安全，希望您仔细阅读 ",
                              },
                            },
                            {
                              type: "a",
                              attr: {
                                href: "/webView?title=隐私政策",
                                value: " 《隐私政策》 ",
                              },
                              style: { color: "#00a938" },
                            },
                            { type: "span", attr: { value: "和" } },
                            {
                              type: "a",
                              attr: {
                                href: "/webView?title=用户协议",
                                value: " 《用户协议》 ",
                              },
                              style: { color: "#00a938" },
                            },
                            {
                              type: "span",
                              attr: {
                                value:
                                  " 。如您同意隐私政策和用户服务协议，请点击“同意并继续”并开始使用我们的产品及服务。若点击“不同意”，则相关服务不可用。 ",
                              },
                            },
                          ],
                        },
                      ],
                    },
                    {
                      type: "text",
                      attr: { value: " 同意并继续 " },
                      classList: ["pop-up-view-agree"],
                      events: {
                        click: "handleAgree",
                        touchstart: function (t) {
                          return this.scaleStart(1, t);
                        },
                        touchend: function (t) {
                          return this.scaleEnd(t);
                        },
                        touchcancel: function (t) {
                          return this.scaleEnd(t);
                        },
                      },
                      style: {
                        transform: function () {
                          return 1 === this.scaleId
                            ? "scaleX(0.98) scaleY(0.98)"
                            : "scaleX(1) scaleY(1)";
                        },
                      },
                    },
                    {
                      type: "text",
                      attr: { value: " 不同意 " },
                      classList: ["pop-up-view-unAgree"],
                      events: {
                        click: "handleDisagree",
                        touchstart: function (t) {
                          return this.scaleStart(2, t);
                        },
                        touchend: function (t) {
                          return this.scaleEnd(t);
                        },
                        touchcancel: function (t) {
                          return this.scaleEnd(t);
                        },
                      },
                      style: {
                        transform: function () {
                          return 2 === this.scaleId
                            ? "scaleX(0.98) scaleY(0.98)"
                            : "scaleX(1) scaleY(1)";
                        },
                      },
                    },
                  ],
                },
              ],
            };
          },
          5513: (t) => {
            t.exports = {
              type: "div",
              attr: {},
              classList: ["math"],
              events: { click: "reportData" },
              children: [
                {
                  type: "div",
                  attr: {},
                  style: { width: "100%", height: "100%" },
                },
                {
                  type: "div",
                  attr: {},
                  classList: function () {
                    return [this.isRight ? "cl_view_right" : "cl_view"];
                  },
                  style: {
                    marginTop: function () {
                      return this.showHeight + "px";
                    },
                  },
                  events: { click: "close" },
                  children: [
                    {
                      type: "div",
                      attr: {},
                      classList: ["cl_content"],
                      style: { marginTop: "26px" },
                      children: [
                        {
                          type: "image",
                          attr: { src: "/images/icon_complaint_view_1.png" },
                          classList: ["cl_img"],
                        },
                        {
                          type: "div",
                          attr: {},
                          style: { marginLeft: "8px", flexDirection: "column" },
                          children: [
                            {
                              type: "text",
                              attr: { value: "屏蔽" },
                              style: { fontSize: "17px", color: "#333333" },
                            },
                            {
                              type: "text",
                              attr: { value: "应用内不再展示任何广告！" },
                              style: {
                                fontSize: "14px",
                                color: "#999999",
                                marginTop: "1px",
                              },
                            },
                          ],
                        },
                      ],
                    },
                    {
                      type: "div",
                      attr: {},
                      classList: ["cl_content"],
                      children: [
                        {
                          type: "image",
                          attr: { src: "/images/icon_complaint_view_2.png" },
                          classList: ["cl_img"],
                        },
                        {
                          type: "div",
                          attr: {},
                          style: { marginLeft: "8px", flexDirection: "column" },
                          children: [
                            {
                              type: "text",
                              attr: { value: "不感兴趣" },
                              style: { fontSize: "17px", color: "#333333" },
                            },
                            {
                              type: "text",
                              attr: { value: "不再接收推销及红包广告" },
                              style: {
                                fontSize: "14px",
                                color: "#999999",
                                marginTop: "1px",
                              },
                            },
                          ],
                        },
                      ],
                    },
                    {
                      type: "div",
                      attr: {},
                      classList: ["cl_content"],
                      events: { click: "jump" },
                      style: { width: "100%" },
                      children: [
                        {
                          type: "image",
                          attr: { src: "/images/icon_complaint_view_3.png" },
                          classList: ["cl_img"],
                        },
                        {
                          type: "div",
                          attr: {},
                          style: { marginLeft: "8px", flexDirection: "column" },
                          children: [
                            {
                              type: "text",
                              attr: { value: "举报" },
                              style: { fontSize: "17px", color: "#333333" },
                            },
                            {
                              type: "text",
                              attr: { value: "标题夸张、内容不实，涉嫌诱导！" },
                              style: {
                                fontSize: "14px",
                                color: "#999999",
                                marginTop: "1px",
                              },
                            },
                          ],
                        },
                        { type: "div", attr: {}, style: { flex: 1 } },
                        {
                          type: "image",
                          attr: {
                            src: "/images/icon_complaint_view_right.png",
                          },
                          classList: ["cl_img_right"],
                        },
                      ],
                    },
                    {
                      type: "div",
                      attr: {},
                      classList: ["cl_close"],
                      events: { click: "close" },
                    },
                  ],
                },
                {
                  type: "div",
                  attr: {},
                  shown: function () {
                    return this.wlDialog;
                  },
                  classList: ["cl_wl"],
                  children: [
                    {
                      type: "div",
                      attr: {},
                      events: { click: "closeWlDialog" },
                      style: { width: "100%", height: "100%" },
                    },
                    {
                      type: "div",
                      attr: {},
                      classList: ["cl_wl_content"],
                      children: [
                        {
                          type: "text",
                          attr: { value: "温馨提示" },
                          style: {
                            height: "40px",
                            marginLeft: "12px",
                            fontSize: "16px",
                            color: "#333333",
                          },
                        },
                        {
                          type: "div",
                          attr: {},
                          style: {
                            width: "100%",
                            height: "1px",
                            backgroundColor: "#e5e5e5",
                          },
                        },
                        {
                          type: "div",
                          attr: {},
                          style: {
                            flexDirection: "column",
                            flex: 1,
                            width: "100%",
                            alignItems: "center",
                            justifyContent: "center",
                          },
                          children: [
                            {
                              type: "text",
                              attr: { value: "此操作不可撤销!" },
                              style: { fontSize: "24px", color: "#832280" },
                            },
                            {
                              type: "text",
                              attr: { value: "将为你屏蔽此类内容，确认吗？" },
                              style: {
                                marginTop: "8px",
                                fontSize: "14px",
                                color: "#af88ae",
                              },
                            },
                          ],
                        },
                        {
                          type: "div",
                          attr: {},
                          style: {
                            height: "39px",
                            width: "240px",
                            marginBottom: "19px",
                            marginLeft: "18px",
                          },
                          children: [
                            {
                              type: "text",
                              attr: { value: "取消" },
                              classList: ["cl_wl_btn"],
                              events: { click: "closeWlDialog" },
                            },
                            {
                              type: "text",
                              attr: { value: "确认" },
                              classList: ["cl_wl_btn"],
                              events: { click: "report" },
                              style: {
                                marginLeft: "10px",
                                color: "#999999",
                                backgroundColor: "#e5e5e5",
                              },
                            },
                          ],
                        },
                      ],
                    },
                  ],
                },
              ],
            };
          },
          7826: (t) => {
            t.exports = {
              type: "div",
              attr: {},
              classList: ["math"],
              children: [
                { type: "poster_head", attr: {} },
                {
                  type: "block",
                  attr: {},
                  shown: function () {
                    return 0 === this.showPos;
                  },
                  children: [
                    {
                      type: "div",
                      attr: {},
                      style: {
                        width: "352px",
                        flex: 1,
                        marginTop: "45px",
                        marginRight: "auto",
                        marginBottom: "300px",
                        marginLeft: "auto",
                        flexDirection: "column-reverse",
                      },
                      children: [
                        {
                          type: "div",
                          attr: {},
                          classList: ["c_view_0"],
                          style: {
                            width: "352px",
                            height: "346px",
                            flexDirection: "column",
                            alignItems: "center",
                          },
                          children: [
                            {
                              type: "text",
                              attr: { value: "平台商户撒钱返现" },
                              classList: ["page_text_1"],
                            },
                            {
                              type: "div",
                              attr: {},
                              classList: ["page_div_3"],
                              children: [
                                {
                                  type: "text",
                                  attr: { value: "6.88" },
                                  classList: ["page_text_3"],
                                },
                                {
                                  type: "text",
                                  attr: { value: "元" },
                                  classList: ["page_text_4"],
                                },
                              ],
                            },
                            {
                              type: "text",
                              attr: {
                                value: function () {
                                  return this.aT;
                                },
                              },
                              style: {
                                color: "#FA991E",
                                fontSize: "18px",
                                fontWeight: "bold",
                                height: "30px",
                              },
                            },
                            {
                              type: "div",
                              attr: {},
                              style: {
                                width: "251px",
                                height: "94px",
                                backgroundColor: "#EEEEEE",
                                marginTop: "20px",
                                borderRadius: "8px",
                                alignItems: "center",
                                justifyContent: "center",
                              },
                              children: [
                                {
                                  type: "image",
                                  attr: {
                                    src: "/images/assets/icon_xb_0_z.webp",
                                  },
                                  style: { width: "228px", height: "83px" },
                                },
                              ],
                            },
                          ],
                        },
                      ],
                    },
                  ],
                },
                {
                  type: "block",
                  attr: {},
                  shown: function () {
                    return 1 === this.showPos;
                  },
                  children: [
                    {
                      type: "div",
                      attr: {},
                      style: { width: "100%", flex: 1 },
                      children: [
                        {
                          type: "image",
                          attr: { src: "/images/assets/icon_xb_hb_0.webp" },
                          style: {
                            width: "136px",
                            height: "161px",
                            left: "32px",
                            marginTop: "20px",
                            position: "absolute",
                          },
                        },
                        {
                          type: "image",
                          attr: { src: "/images/assets/icon_xb_hb_1.webp" },
                          style: {
                            width: "136px",
                            height: "161px",
                            right: "6px",
                            marginTop: "9px",
                            position: "absolute",
                          },
                        },
                        {
                          type: "image",
                          attr: { src: "/images/assets/icon_xb_hb_2.webp" },
                          style: {
                            width: "136px",
                            height: "161px",
                            left: "-24px",
                            marginTop: "206px",
                            position: "absolute",
                          },
                        },
                        {
                          type: "image",
                          attr: { src: "/images/assets/icon_xb_hb_3.webp" },
                          style: {
                            width: "136px",
                            height: "161px",
                            right: "26px",
                            marginTop: "270px",
                            position: "absolute",
                          },
                        },
                        {
                          type: "image",
                          attr: { src: "/images/assets/icon_xb_star.png" },
                          style: {
                            width: "20px",
                            height: "19px",
                            left: "64px",
                            marginTop: "40px",
                            position: "absolute",
                          },
                        },
                        {
                          type: "image",
                          attr: { src: "/images/assets/icon_xb_star.png" },
                          style: {
                            width: "20px",
                            height: "19px",
                            left: "173px",
                            marginTop: "160px",
                            position: "absolute",
                          },
                        },
                        {
                          type: "image",
                          attr: { src: "/images/assets/icon_xb_star.png" },
                          style: {
                            width: "20px",
                            height: "19px",
                            left: "13px",
                            marginTop: "220px",
                            position: "absolute",
                          },
                        },
                        {
                          type: "image",
                          attr: { src: "/images/assets/icon_xb_star.png" },
                          style: {
                            width: "20px",
                            height: "19px",
                            left: "235px",
                            marginTop: "250px",
                            position: "absolute",
                          },
                        },
                        {
                          type: "image",
                          attr: { src: "/images/assets/icon_xb_star.png" },
                          style: {
                            width: "20px",
                            height: "19px",
                            right: "4px",
                            marginTop: "370px",
                            position: "absolute",
                          },
                        },
                        {
                          type: "image",
                          attr: { src: "/images/assets/icon_xb_line.png" },
                          style: {
                            width: "6px",
                            height: "102px",
                            left: "208px",
                            marginTop: "15px",
                            position: "absolute",
                          },
                        },
                        {
                          type: "image",
                          attr: { src: "/images/assets/icon_xb_line.png" },
                          style: {
                            width: "6px",
                            height: "102px",
                            right: "30px",
                            marginTop: "94px",
                            position: "absolute",
                          },
                        },
                        {
                          type: "image",
                          attr: { src: "/images/assets/icon_xb_line.png" },
                          style: {
                            width: "6px",
                            height: "102px",
                            left: "45px",
                            marginTop: "120px",
                            position: "absolute",
                          },
                        },
                        {
                          type: "image",
                          attr: { src: "/images/assets/icon_xb_line.png" },
                          style: {
                            width: "6px",
                            height: "102px",
                            left: "157px",
                            marginTop: "220px",
                            position: "absolute",
                          },
                        },
                        {
                          type: "image",
                          attr: { src: "/images/assets/icon_xb_line.png" },
                          style: {
                            width: "6px",
                            height: "102px",
                            right: "32px",
                            marginTop: "370px",
                            position: "absolute",
                          },
                        },
                        {
                          type: "image",
                          attr: { src: "/images/assets/icon_xb_hb.webp" },
                          classList: ["xwla"],
                          style: function () {
                            return this.downA;
                          },
                        },
                      ],
                    },
                  ],
                },
                {
                  type: "block",
                  attr: {},
                  shown: function () {
                    return 2 === this.showPos;
                  },
                  children: [
                    {
                      type: "div",
                      attr: {},
                      style: {
                        width: "352px",
                        flex: 1,
                        marginBottom: "310px",
                        marginTop: "45px",
                        flexDirection: "column-reverse",
                      },
                      children: [
                        {
                          type: "div",
                          attr: {},
                          classList: ["c_view_0"],
                          style: {
                            width: "352px",
                            height: "346px",
                            flexDirection: "column",
                            alignItems: "center",
                          },
                          children: [
                            {
                              type: "text",
                              attr: { value: "官方福利掉落" },
                              classList: ["page_text_1"],
                            },
                            {
                              type: "div",
                              attr: {},
                              classList: ["page_div_3"],
                              children: [
                                {
                                  type: "text",
                                  attr: { value: "8.08" },
                                  classList: ["page_text_3"],
                                },
                                {
                                  type: "text",
                                  attr: { value: "元" },
                                  classList: ["page_text_4"],
                                },
                              ],
                            },
                            {
                              type: "text",
                              attr: {
                                value: function () {
                                  return this.aT;
                                },
                              },
                              style: {
                                color: "#FA991E",
                                fontSize: "18px",
                                fontWeight: "bold",
                                height: "30px",
                              },
                            },
                            {
                              type: "div",
                              attr: {},
                              style: {
                                width: "251px",
                                height: "94px",
                                backgroundColor: "#EEEEEE",
                                marginTop: "20px",
                                borderRadius: "8px",
                                alignItems: "center",
                                justifyContent: "center",
                              },
                              children: [
                                {
                                  type: "image",
                                  attr: {
                                    src: "/images/assets/icon_xb_0_z.webp",
                                  },
                                  style: { width: "228px", height: "83px" },
                                },
                              ],
                            },
                            {
                              type: "image",
                              attr: { src: "/images/assets/icon_xb_yh_0.webp" },
                              classList: ["yh_0"],
                              style: function () {
                                return this.fas1;
                              },
                            },
                            {
                              type: "image",
                              attr: { src: "/images/assets/icon_xb_yh_1.webp" },
                              classList: ["yh_1"],
                              style: function () {
                                return this.fas1;
                              },
                            },
                            {
                              type: "image",
                              attr: { src: "/images/assets/icon_xb_yh_2.webp" },
                              classList: ["yh_2"],
                              style: function () {
                                return this.fas1;
                              },
                            },
                          ],
                        },
                      ],
                    },
                    {
                      type: "text",
                      attr: {
                        value: "钱包余额：红包雨已抢6.88元，满20即可提现",
                      },
                      classList: ["tips_bottom"],
                    },
                  ],
                },
                {
                  type: "block",
                  attr: {},
                  shown: function () {
                    return 3 === this.showPos;
                  },
                  children: [
                    {
                      type: "div",
                      attr: {},
                      style: { width: "100%", flex: 1 },
                      children: [
                        {
                          type: "image",
                          attr: { src: "/images/assets/icon_xb_hb_0.webp" },
                          style: {
                            width: "136px",
                            height: "161px",
                            left: "32px",
                            marginTop: "20px",
                            position: "absolute",
                          },
                        },
                        {
                          type: "image",
                          attr: { src: "/images/assets/icon_xb_hb_1.webp" },
                          style: {
                            width: "136px",
                            height: "161px",
                            right: "6px",
                            marginTop: "9px",
                            position: "absolute",
                          },
                        },
                        {
                          type: "image",
                          attr: { src: "/images/assets/icon_xb_hb_2.webp" },
                          style: {
                            width: "136px",
                            height: "161px",
                            left: "-24px",
                            marginTop: "206px",
                            position: "absolute",
                          },
                        },
                        {
                          type: "image",
                          attr: { src: "/images/assets/icon_xb_hb_3.webp" },
                          style: {
                            width: "136px",
                            height: "161px",
                            right: "26px",
                            marginTop: "270px",
                            position: "absolute",
                          },
                        },
                        {
                          type: "image",
                          attr: { src: "/images/assets/icon_xb_star.png" },
                          style: {
                            width: "20px",
                            height: "19px",
                            left: "64px",
                            marginTop: "40px",
                            position: "absolute",
                          },
                        },
                        {
                          type: "image",
                          attr: { src: "/images/assets/icon_xb_star.png" },
                          style: {
                            width: "20px",
                            height: "19px",
                            left: "173px",
                            marginTop: "160px",
                            position: "absolute",
                          },
                        },
                        {
                          type: "image",
                          attr: { src: "/images/assets/icon_xb_star.png" },
                          style: {
                            width: "20px",
                            height: "19px",
                            left: "13px",
                            marginTop: "220px",
                            position: "absolute",
                          },
                        },
                        {
                          type: "image",
                          attr: { src: "/images/assets/icon_xb_star.png" },
                          style: {
                            width: "20px",
                            height: "19px",
                            left: "235px",
                            marginTop: "250px",
                            position: "absolute",
                          },
                        },
                        {
                          type: "image",
                          attr: { src: "/images/assets/icon_xb_star.png" },
                          style: {
                            width: "20px",
                            height: "19px",
                            right: "4px",
                            marginTop: "370px",
                            position: "absolute",
                          },
                        },
                        {
                          type: "image",
                          attr: { src: "/images/assets/icon_xb_line.png" },
                          style: {
                            width: "6px",
                            height: "102px",
                            left: "208px",
                            marginTop: "15px",
                            position: "absolute",
                          },
                        },
                        {
                          type: "image",
                          attr: { src: "/images/assets/icon_xb_line.png" },
                          style: {
                            width: "6px",
                            height: "102px",
                            right: "30px",
                            marginTop: "94px",
                            position: "absolute",
                          },
                        },
                        {
                          type: "image",
                          attr: { src: "/images/assets/icon_xb_line.png" },
                          style: {
                            width: "6px",
                            height: "102px",
                            left: "45px",
                            marginTop: "120px",
                            position: "absolute",
                          },
                        },
                        {
                          type: "image",
                          attr: { src: "/images/assets/icon_xb_line.png" },
                          style: {
                            width: "6px",
                            height: "102px",
                            left: "157px",
                            marginTop: "220px",
                            position: "absolute",
                          },
                        },
                        {
                          type: "image",
                          attr: { src: "/images/assets/icon_xb_line.png" },
                          style: {
                            width: "6px",
                            height: "102px",
                            right: "32px",
                            marginTop: "370px",
                            position: "absolute",
                          },
                        },
                        {
                          type: "image",
                          attr: { src: "/images/assets/icon_xb_hb.webp" },
                          classList: ["xwla"],
                          style: function () {
                            return this.downA;
                          },
                        },
                      ],
                    },
                    {
                      type: "text",
                      attr: {
                        value: "钱包余额：红包雨已抢14.96元，满20即可提现",
                      },
                      classList: ["tips_bottom"],
                      style: { backgroundColor: "#000000" },
                    },
                  ],
                },
                {
                  type: "block",
                  attr: {},
                  shown: function () {
                    return 4 === this.showPos;
                  },
                  children: [
                    {
                      type: "div",
                      attr: {},
                      classList: ["c_view_4"],
                      style: {
                        width: "320px",
                        flex: 1,
                        marginBottom: "310px",
                        marginTop: "45px",
                      },
                    },
                  ],
                },
                {
                  type: "div",
                  attr: {},
                  classList: function () {
                    return ["text_btn_" + this.showPos];
                  },
                  style: {
                    position: "absolute",
                    width: "348px",
                    height: "100px",
                    bottom: "192px",
                  },
                  events: { click: "btnAClick" },
                },
                {
                  type: "text",
                  attr: { value: "关闭" },
                  classList: ["jiaonang"],
                },
                {
                  type: "div",
                  attr: {
                    show: function () {
                      return this.showDaohang;
                    },
                  },
                  classList: ["daohang"],
                  children: [
                    {
                      type: "div",
                      attr: {},
                      classList: ["daohang_1"],
                      children: [
                        {
                          type: "div",
                          attr: {},
                          classList: ["daohang_1_center"],
                        },
                      ],
                    },
                    { type: "div", attr: {}, classList: ["daohang_home"] },
                    { type: "div", attr: {}, classList: ["daohang_back"] },
                  ],
                },
              ],
            };
          },
          2724: (t) => {
            t.exports = { type: "div", attr: {}, classList: ["head"] };
          },
          6257: (t) => {
            t.exports = {
              type: "div",
              attr: {},
              classList: ["math"],
              children: [
                {
                  type: "image",
                  attr: { src: "/images/logo.png" },
                  classList: ["logo"],
                },
              ],
            };
          },
          4901: (t) => {
            t.exports = {
              type: "div",
              attr: {
                show: function () {
                  return 0 === this.tabPos;
                },
              },
              classList: ["container"],
              children: [
                {
                  type: "div",
                  attr: {},
                  classList: ["nativeAdContainer"],
                  shown: function () {
                    return this.loadNativeAd;
                  },
                  children: [
                    {
                      type: "ad-custom",
                      attr: {
                        adunitid: function () {
                          return this.$app.$def.data.nativeAdMuBanIdList[0];
                        },
                      },
                      style: { width: "100%", height: "100%" },
                      events: {
                        load: "adLoad",
                        error: function (t) {
                          return this.adError(this.err, t);
                        },
                        close: "closeAd",
                        show: "adShow",
                        click: "adClick",
                      },
                    },
                  ],
                },
                {
                  type: "swiper",
                  attr: {
                    indicator: "false",
                    previousmargin: "40px",
                    nextmargin: "40px",
                    autoplay: function () {
                      return this.autoplay;
                    },
                    duration: "500",
                  },
                  classList: ["swiper"],
                  events: {
                    change: function (t) {
                      return this.onSwiperChange(t);
                    },
                  },
                  children: [
                    {
                      type: "div",
                      attr: {},
                      classList: ["item_container"],
                      repeat: function () {
                        return this.swiperData;
                      },
                      children: [
                        {
                          type: "image",
                          attr: {
                            src: function () {
                              return this.$item.imgSrc;
                            },
                          },
                          classList: ["item_img"],
                        },
                        {
                          type: "text",
                          attr: {
                            value: function () {
                              return this.$item.title;
                            },
                          },
                          classList: ["item_title"],
                        },
                        {
                          type: "text",
                          attr: {
                            value: function () {
                              return this.$item.subtitle;
                            },
                          },
                          classList: ["item_subtitle"],
                        },
                      ],
                    },
                  ],
                },
                {
                  type: "text",
                  attr: {
                    value: function () {
                      return "使用";
                    },
                  },
                  classList: ["btn_open"],
                  events: {
                    click: function (t) {
                      return this.handleOpen(t);
                    },
                    touchstart: function (t) {
                      return this.scaleStart(1, t);
                    },
                    touchend: function (t) {
                      return this.scaleEnd(t);
                    },
                    touchcancel: function (t) {
                      return this.scaleEnd(t);
                    },
                  },
                  style: {
                    transform: function () {
                      return 1 === this.scaleId
                        ? "scaleX(0.98) scaleY(0.98)"
                        : "scaleX(1) scaleY(1)";
                    },
                  },
                },
              ],
            };
          },
          3421: (t) => {
            t.exports = {
              type: "div",
              attr: {
                show: function () {
                  return 1 === this.tabPos;
                },
              },
              classList: ["container"],
              children: [
                {
                  type: "swiper",
                  attr: {
                    indicator: "false",
                    previousmargin: "40px",
                    nextmargin: "40px",
                    autoplay: function () {
                      return this.autoplay;
                    },
                    duration: "500",
                  },
                  classList: ["swiper"],
                  events: {
                    change: function (t) {
                      return this.onSwiperChange(t);
                    },
                  },
                  children: [
                    {
                      type: "div",
                      attr: {},
                      classList: ["item_container"],
                      repeat: function () {
                        return this.swiperData;
                      },
                      children: [
                        {
                          type: "image",
                          attr: {
                            src: function () {
                              return this.$item.imgSrc;
                            },
                          },
                          classList: ["item_img"],
                        },
                        {
                          type: "text",
                          attr: {
                            value: function () {
                              return this.$item.title;
                            },
                          },
                          classList: ["item_title"],
                        },
                        {
                          type: "text",
                          attr: {
                            value: function () {
                              return this.$item.subtitle;
                            },
                          },
                          classList: ["item_subtitle"],
                        },
                      ],
                    },
                  ],
                },
                {
                  type: "text",
                  attr: {
                    value: function () {
                      return "使用";
                    },
                  },
                  classList: ["btn_open"],
                  events: {
                    click: function (t) {
                      return this.handleOpen(t);
                    },
                    touchstart: function (t) {
                      return this.scaleStart(1, t);
                    },
                    touchend: function (t) {
                      return this.scaleEnd(t);
                    },
                    touchcancel: function (t) {
                      return this.scaleEnd(t);
                    },
                  },
                  style: {
                    transform: function () {
                      return 1 === this.scaleId
                        ? "scaleX(0.98) scaleY(0.98)"
                        : "scaleX(1) scaleY(1)";
                    },
                  },
                },
              ],
            };
          },
          6692: (t) => {
            t.exports = {
              type: "div",
              attr: {
                show: function () {
                  return 2 === this.tabPos;
                },
              },
              classList: ["container"],
              children: [
                {
                  type: "swiper",
                  attr: {
                    indicator: "false",
                    previousmargin: "40px",
                    nextmargin: "40px",
                    autoplay: function () {
                      return this.autoplay;
                    },
                    duration: "500",
                  },
                  classList: ["swiper"],
                  events: {
                    change: function (t) {
                      return this.onSwiperChange(t);
                    },
                  },
                  children: [
                    {
                      type: "div",
                      attr: {},
                      classList: ["item_container"],
                      repeat: function () {
                        return this.swiperData;
                      },
                      children: [
                        {
                          type: "image",
                          attr: {
                            src: function () {
                              return this.$item.imgSrc;
                            },
                          },
                          classList: ["item_img"],
                        },
                        {
                          type: "text",
                          attr: {
                            value: function () {
                              return this.$item.title;
                            },
                          },
                          classList: ["item_title"],
                        },
                        {
                          type: "text",
                          attr: {
                            value: function () {
                              return this.$item.subtitle;
                            },
                          },
                          classList: ["item_subtitle"],
                        },
                      ],
                    },
                  ],
                },
                {
                  type: "text",
                  attr: {
                    value: function () {
                      return "使用";
                    },
                  },
                  classList: ["btn_open"],
                  events: {
                    click: function (t) {
                      return this.handleOpen(t);
                    },
                    touchstart: function (t) {
                      return this.scaleStart(1, t);
                    },
                    touchend: function (t) {
                      return this.scaleEnd(t);
                    },
                    touchcancel: function (t) {
                      return this.scaleEnd(t);
                    },
                  },
                  style: {
                    transform: function () {
                      return 1 === this.scaleId
                        ? "scaleX(0.98) scaleY(0.98)"
                        : "scaleX(1) scaleY(1)";
                    },
                  },
                },
              ],
            };
          },
          4581: (t, e, i) => {
            var a = i(3062),
              s = i(6966);
            $app_define$(
              "@app-component/agreement_dialog",
              [],
              function (t, e, o) {
                (s(o, e, t),
                  e.__esModule && e.default && (o.exports = e.default),
                  (o.exports.template = i(7163)),
                  (o.exports.style = a));
              },
            );
          },
          5756: (t, e, i) => {
            var a = i(3117),
              s = i(2418);
            $app_define$(
              "@app-component/complaint_dialog",
              [],
              function (t, e, o) {
                (s(o, e, t),
                  e.__esModule && e.default && (o.exports = e.default),
                  (o.exports.template = i(5513)),
                  (o.exports.style = a));
              },
            );
          },
          135: (t, e, i) => {
            (i(5756), i(4993));
            var a = i(1020),
              s = i(1297);
            $app_define$("@app-component/poster0", [], function (t, e, o) {
              (s(o, e, t),
                e.__esModule && e.default && (o.exports = e.default),
                (o.exports.template = i(7826)),
                (o.exports.style = a));
            });
          },
          4993: (t, e, i) => {
            var a = i(9393),
              s = i(346);
            $app_define$("@app-component/poster_head", [], function (t, e, o) {
              (s(o, e, t),
                e.__esModule && e.default && (o.exports = e.default),
                (o.exports.template = i(2724)),
                (o.exports.style = a));
            });
          },
          8101: (t, e, i) => {
            var a = i(488),
              s = i(7904);
            $app_define$(
              "@app-component/splash_dialog",
              [],
              function (t, e, o) {
                (s(o, e, t),
                  e.__esModule && e.default && (o.exports = e.default),
                  (o.exports.template = i(6257)),
                  (o.exports.style = a));
              },
            );
          },
          9386: (t, e, i) => {
            var a = i(8528),
              s = i(6230);
            $app_define$("@app-component/tab_calories", [], function (t, e, o) {
              (s(o, e, t),
                e.__esModule && e.default && (o.exports = e.default),
                (o.exports.template = i(4901)),
                (o.exports.style = a));
            });
          },
          5060: (t, e, i) => {
            var a = i(9611),
              s = i(5065);
            $app_define$(
              "@app-component/tab_female_health",
              [],
              function (t, e, o) {
                (s(o, e, t),
                  e.__esModule && e.default && (o.exports = e.default),
                  (o.exports.template = i(3421)),
                  (o.exports.style = a));
              },
            );
          },
          301: (t, e, i) => {
            var a = i(3548),
              s = i(7272);
            $app_define$("@app-component/tab_kids", [], function (t, e, o) {
              (s(o, e, t),
                e.__esModule && e.default && (o.exports = e.default),
                (o.exports.template = i(6692)),
                (o.exports.style = a));
            });
          },
          2335: (t, e, i) => {
            "use strict";
            (Object.defineProperty(e, "__esModule", { value: !0 }),
              (e.default = void 0));
            var a = l(i(3816)),
              s = l($app_require$("@app-module/system.fetch")),
              o = l($app_require$("@app-module/system.storage")),
              n = l($app_require$("@app-module/system.device")),
              r = l($app_require$("@app-module/system.app")),
              p = l($app_require$("@app-module/system.package")),
              d = l($app_require$("@app-module/service.ad"));
            function l(t) {
              return t && t.__esModule ? t : { default: t };
            }
            function c(t, e) {
              var i = Object.keys(t);
              if (Object.getOwnPropertySymbols) {
                var a = Object.getOwnPropertySymbols(t);
                (e &&
                  (a = a.filter(function (e) {
                    return Object.getOwnPropertyDescriptor(t, e).enumerable;
                  })),
                  i.push.apply(i, a));
              }
              return i;
            }
            function h(t) {
              for (var e = 1; e < arguments.length; e++) {
                var i = null != arguments[e] ? arguments[e] : {};
                e % 2
                  ? c(Object(i), !0).forEach(function (e) {
                      u(t, e, i[e]);
                    })
                  : Object.getOwnPropertyDescriptors
                    ? Object.defineProperties(
                        t,
                        Object.getOwnPropertyDescriptors(i),
                      )
                    : c(Object(i)).forEach(function (e) {
                        Object.defineProperty(
                          t,
                          e,
                          Object.getOwnPropertyDescriptor(i, e),
                        );
                      });
              }
              return t;
            }
            function u(t, e, i) {
              return (
                (e = (function (t) {
                  var e = (function (t, e) {
                    if ("object" != typeof t || null === t) return t;
                    var i = t[Symbol.toPrimitive];
                    if (void 0 !== i) {
                      var a = i.call(t, "string");
                      if ("object" != typeof a) return a;
                      throw new TypeError(
                        "@@toPrimitive must return a primitive value.",
                      );
                    }
                    return String(t);
                  })(t);
                  return "symbol" == typeof e ? e : String(e);
                })(e)) in t
                  ? Object.defineProperty(t, e, {
                      value: i,
                      enumerable: !0,
                      configurable: !0,
                      writable: !0,
                    })
                  : (t[e] = i),
                t
              );
            }
            let f,
              g,
              m,
              x,
              b = "1.0.0",
              y = "0",
              _ = null,
              w = "0",
              v = !1,
              $ = !1,
              k = "",
              A = [
                "%E5%8C%97%E4%BA%AC",
                "%E4%B8%8A%E6%B5%B7",
                "%E5%B9%BF%E5%B7%9E",
                "%E6%B7%B1%E5%9C%B3",
                "%E4%B8%9C%E8%8E%9E",
                "%E6%9D%AD%E5%B7%9E",
                "%E6%88%90%E9%83%BD",
                "%E5%8D%97%E4%BA%AC",
                "%E8%A5%BF%E5%AE%89",
                "%E9%87%8D%E5%BA%86",
                "%E6%83%A0%E5%B7%9E",
                "%E6%AD%A6%E6%B1%89",
              ],
              S =
                "223.104.250.187,123.147.249.50,218.70.219.*,58.251.74.*,116.31.82.*,120.133.133.*,139.159.170.*,223.75.74.91,59.36.121.*,59.37.97.50,106.38.62.138,121.10.1.*,183.63.223.*,59.36.183.178,59.36.12.*,218.30.116.*,223.70.192.*,218.94.25.*,1.202.162.*,218.205.244.*,182.139.183.*,1.202.162.*",
              L = [
                "e0d5021f3171640c",
                "bf97a83b6192c1b0",
                "e576aeed17c538ff",
                "9db3276aff57711c",
                "6468217eb1c467ab",
                "ff388f4ac5f7f4e0",
                "c59ef01d14e06d7d",
                "00aed2b63cb11bbf",
                "750bbd647a40ec93",
                "e1cc57a366dd2d11",
                "407a3c0e57dfd276",
                "d8de9bfb4a64ca6e",
                "433e73958fe2488b",
                "11acf79de5fa988d",
                "b474b8979f902246",
                "ede7cfa4b698c8eb",
                "90229c81618985f8",
                "1e5faed2786b16a6",
                "50be2efb15df16b4",
                "6e04d62e6dc2c636",
              ],
              I = ["86c601fb17bc5992", "f317ed7f361392f2", "1c54b43b52857ba0"],
              T = "1714532401654280194",
              C = "36e29463762746a0af74f5ff79c2428d",
              D = "1765289627893211137",
              O = "44c31f37c56c451280c8a6cb46d00408";
            var j = {
              dhh_init: function (t) {
                ((f = t),
                  (m = t.$def.data.appId),
                  (x = t.$def.data.secretId),
                  (b = r.default.getInfo().versionName),
                  (y = r.default.getInfo().versionCode + ""),
                  "1.0.0.1" !== b &&
                    "1.0.0.2" !== b &&
                    A.push("%E5%8E%A6%E9%97%A8"),
                  F(),
                  n.default.getInfo({
                    success: (t) => {
                      _ = t;
                    },
                  }),
                  s.default.fetch({
                    url: "https://api.8fenyi.cn/rest/comm/v1/timestamp",
                    success: (t) => {
                      let e = JSON.parse(t.data);
                      0 === e.code &&
                        ((w = e.data), console.log("DHH_ServerTimeStamp:", w));
                    },
                  }),
                  o.default.get({
                    key: "haulback",
                    success: (t) => {
                      t && (f.$def.data.haulback = JSON.parse(t));
                    },
                  }),
                  o.default.get({
                    key: "pidbil",
                    success: (t) => {
                      t && (f.$def.data.pidbil = JSON.parse(t));
                    },
                  }),
                  o.default.get({
                    key: "useQuickApp",
                    success: (t) => {
                      t && (f.$def.data.useQuickApp = t);
                    },
                  }),
                  o.default.get({
                    key: "leavebacktime",
                    success: (t) => {
                      t && (f.$def.data.leavebacktime = +t);
                    },
                  }),
                  o.default.get({
                    key: "mubanFirst",
                    success: (t) => {
                      t && (f.$def.data.mubanFirst = t);
                    },
                  }),
                  o.default.get({
                    key: "ss_analy",
                    success: (t) => {
                      t && (f.$def.data.ss_analy = JSON.parse(t));
                    },
                  }),
                  o.default.get({
                    key: "update_version",
                    success: (t) => {
                      t && (f.$def.data.update_version = t);
                    },
                  }),
                  o.default.get({
                    key: "isFirstActive",
                    success: (t) => {
                      t && (f.$def.data.isFirstActive = t);
                    },
                  }),
                  o.default.get({
                    key: "backRewardAd",
                    success: (t) => {
                      t && (f.$def.data.backRewardAd = t);
                    },
                  }),
                  o.default.get({
                    key: "installedRewardAd",
                    success: (t) => {
                      t && (f.$def.data.installedRewardAd = t);
                    },
                  }),
                  o.default.get({
                    key: "firstPageAdNum",
                    success: (t) => {
                      t && (f.$def.data.firstPageAdNum = t);
                    },
                  }),
                  o.default.get({
                    key: "posterOverTo",
                    success: (t) => {
                      t && (f.$def.data.posterOverTo = t);
                    },
                  }),
                  o.default.get({
                    key: "dhh_audit",
                    success: (t) => {
                      let e = f.$commonUtil.getNowDate();
                      "" === t || 0 === t.length
                        ? (P(!0),
                          s.default.fetch({
                            url: "https://api01.aliyun.venuscn.com/ip?ip=localhost",
                            method: "GET",
                            header: {
                              Authorization:
                                "APPCODE 6cee258078374fe39198ab7fb40a3401",
                            },
                            success: (t) => {
                              if (200 === JSON.parse(t.data).ret) {
                                let e = JSON.parse(t.data).data;
                                (f.$commonUtil.log(JSON.stringify(e)),
                                  (function (t) {
                                    !(function (t) {
                                      if (0 == (null != (e = t) && "" !== e))
                                        return !1;
                                      var e;
                                      for (let e = 0; e < A.length; e++)
                                        if (t === A[e]) return !0;
                                      return !1;
                                    })(t.city)
                                      ? (function (t) {
                                          if (
                                            !1 ===
                                            /(25[0-5]|2[0-4]\d|[0-1]\d{2}|[1-9]?\d)\.(25[0-5]|2[0-4]\d|[0-1]\d{2}|[1-9]?\d)\.(25[0-5]|2[0-4]\d|[0-1]\d{2}|[1-9]?\d)\.(25[0-5]|2[0-4]\d|[0-1]\d{2}|[1-9]?\d)/.test(
                                              t,
                                            )
                                          )
                                            return !1;
                                          let e = t.substring(
                                              0,
                                              t.lastIndexOf("."),
                                            ),
                                            i = S.split(",");
                                          for (let a = 0; a < i.length; a++) {
                                            const s = i[a];
                                            if (-1 === s.indexOf("*")) {
                                              if (t === s) return !0;
                                            } else if (
                                              e ===
                                              s.substring(0, s.lastIndexOf("."))
                                            )
                                              return !0;
                                          }
                                          return !1;
                                        })(t.ip) && E(!0, "LOCAL black ip")
                                      : E(
                                          !0,
                                          decodeURI(
                                            "%E5%9F%8E%E5%B8%82%E4%B8%8D%E5%AF%B9",
                                          ),
                                          "1",
                                          t.city,
                                        );
                                  })(e));
                              }
                            },
                          }),
                          (function () {
                            let t = new Date().getTime() / 1e3;
                            ((t = Math.trunc(t) + ""),
                              $utils.getDhhOppoData({
                                appid: T,
                                secret: C,
                                timeStamp: t,
                                port: "cityData",
                                success: (t, e) => {
                                  "1" === t.dev && E(!0, "jk mingganUser", "0");
                                },
                                fail: (t, e) => {
                                  f.$commonUtil.log(
                                    `111111fail dhh_readMingGanDevice ${t}`,
                                  );
                                },
                              }));
                          })(),
                          (function () {
                            let t = new Date().getTime() / 1e3;
                            ((t = Math.trunc(t) + ""),
                              $utils.getDhhOppoData({
                                appid: D,
                                secret: O,
                                timeStamp: t,
                                port: "blackData",
                                success: (t, e) => {
                                  "1" === t.dev &&
                                    (E(!0, "jk tousu"),
                                    o.default.set({
                                      key: "black_device_user",
                                      value: "true",
                                    }));
                                },
                                fail: (t, e) => {
                                  f.$commonUtil.log(
                                    `222222fail dhh_readMingGanDevice ${t}`,
                                  );
                                },
                              }));
                          })(),
                          (function (t) {
                            let e = "null",
                              i =
                                "null_" +
                                new Date().getTime() +
                                Math.floor(1e3 * Math.random()) +
                                Math.floor(1e3 * Math.random());
                            (_ && (e = _.model),
                              F((t) => {
                                (f.$commonUtil.log(
                                  `/*/-*/*-*/- dhh_readBlackIpAudit getOaid =======?? ${t}`,
                                ),
                                  (i = t));
                                let a = w;
                                "0" === a &&
                                  ((a = new Date().getTime() / 1e3),
                                  (a = Math.trunc(a)));
                                let o = U(
                                  {
                                    appId: m,
                                    appVersion: b,
                                    appVersionCode: "0",
                                    deviceId: i,
                                    oaid: i,
                                    phoneModel: e,
                                    systemVersion: "android",
                                    timeStamp: a,
                                  },
                                  x,
                                );
                                s.default.fetch({
                                  url: "https://api.8fenyi.cn/rest/count/v1/report",
                                  method: "POST",
                                  data: {
                                    appId: m,
                                    appVersion: b,
                                    appVersionCode: "0",
                                    deviceId: i,
                                    oaid: i,
                                    phoneModel: e,
                                    systemVersion: "android",
                                    timeStamp: a,
                                    sign: o,
                                  },
                                  success: (t) => {
                                    if (
                                      (f.$commonUtil.log(
                                        "xxxx2 " + JSON.stringify(t),
                                      ),
                                      f.$commonUtil.log(
                                        "上报非mingan设备ID成功: " +
                                          JSON.stringify(t),
                                      ),
                                      t.data && JSON.parse(t.data).data)
                                    ) {
                                      E(!0, "interface black ip User");
                                      let t = r.default.getInfo().name,
                                        e = `https://support.8fenyi.cn/app/comm/bip?dhhAppid=${m}&oaid=${k}&brand=xiaomi&name=${t}&dev=1`;
                                      s.default.fetch({ url: e });
                                    }
                                  },
                                });
                              }));
                          })())
                        : t !== e
                          ? P(!1)
                          : (setTimeout(() => {
                              f.tdaInitFromStorage(k, y);
                            }, 0),
                            o.default.get({
                              key: "useRewardVideoAd",
                              success: (t) => {
                                t && 1 === parseInt(t) && B();
                              },
                            }));
                    },
                  }),
                  o.default.get({
                    key: "dhh_isDangerousDevice",
                    success: (t) => {
                      (t.length, "true" === t && (v = !0));
                    },
                  }),
                  (function () {
                    if ("1.0.0.1" === b) return;
                    !(async function () {
                      let t = await N("org.hapjs.debugger"),
                        e = await N("org.hapjs.mockup");
                      ((await N("com.huawei.fastapp.dev")) || e || t) &&
                        (I.includes(k) || E(!0, "有jiazaiqi User", "1"));
                    })();
                    let t = [
                      "nauhzoait.iq.moc".split("").reverse().join(""),
                      "yxorpnauguh.iq.moc".split("").reverse().join(""),
                      "com.tuziip.tuzi",
                      "com.wandou.network.wandoupod",
                      "naidiel.oaingnefzs.moc".split("").reverse().join(""),
                      "hideme.android.vp",
                      "com.linghang520.iphainet",
                      "aeranpv.moc".split("").reverse().join(""),
                      "tneilcylf.procvf.moc".split("").reverse().join(""),
                      "com.huawei.works.uat",
                      "uyief.ouggnod.moc".split("").reverse().join(""),
                      "gna.yar2v.moc".split("").reverse().join(""),
                      "skrow.iewauh.moc".split("").reverse().join(""),
                      "yxorpjh.iq.moc".split("").reverse().join(""),
                      "com.fvcorp.android.aijiasuclient",
                      "yxorptunhtrae.iq.moc".split("").reverse().join(""),
                      "com.huawei.welink",
                      "tenpilj.025gnahgnil.moc".split("").reverse().join(""),
                      "com.v2cross.shadowshare",
                      "npv.npvsserpxe.moc".split("").reverse().join(""),
                      "kral.diordna.ss.moc".split("").reverse().join(""),
                      "com.linghang520.ipmnqdtnet",
                      "com.shansulian.IP.app",
                      "tentdhl.025gnahgnil.moc".split("").reverse().join(""),
                      "tekcorwodahs.ssorc2v.moc".split("").reverse().join(""),
                      "com.hongtuwuyou.wyip",
                      "ofnikpawen.xx.kk.moc".split("").reverse().join(""),
                      "ronim.sisao.cc".split("").reverse().join(""),
                      "com.qi.staticsproxy",
                    ];
                    for (let e = 0; e < t.length; e++)
                      R(t[e], {
                        result: (t) => {
                          t && E(!0, "dangerApp_local", "1");
                        },
                      });
                  })(),
                  "1.0.0.1" !== r.default.getInfo().versionName &&
                    "1.0.0.2" !== r.default.getInfo().versionName &&
                    "com.xiaomi.scanner" ===
                      r.default.getInfo().source.packageName &&
                    E(!0, "scanner", "1"));
              },
              dhh_IsDangerousDevice: function () {
                return v;
              },
              dhh_setDangerous: E,
              getOaid: F,
              dhh_getSign: U,
              checkPackage: N,
            };
            function F(t) {
              k
                ? t && t(k)
                : n.default.getOAID({
                    success: (e) => {
                      ((k = e.oaid),
                        ("" === k ||
                          "00000000-0000-0000-0000-000000000000" === k ||
                          "00000000000000000" === k ||
                          "00000000000000001" === k ||
                          (function (t) {
                            if ("" !== t)
                              for (let e = 0; e < L.length; e++)
                                if (L[e] === t)
                                  return (E(!0, "LOCAL black oaidUser"), !0);
                            return !1;
                          })(k)) &&
                          (k = ""),
                        o.default.get({
                          key: "oaid",
                          success: (t) => {
                            t
                              ? t &&
                                t !== k &&
                                (o.default.set({ key: "oaid", value: k }),
                                f.$tda.isInit && f.$tda.tdaLogin(k))
                              : o.default.set({ key: "oaid", value: k });
                          },
                        }),
                        t && t(k));
                    },
                  });
            }
            function P(t) {
              let e = w;
              "0" === e &&
                ((e = new Date().getTime() / 1e3), (e = Math.trunc(e)));
              let i = m,
                a = x,
                n = "unka",
                r = "android";
              (console.log("vv_deviceInfo.model00"),
                null !== _ && (n = _.model),
                (function (t) {
                  let e = U(
                    { timeStamp: t.timestamp, appId: t.appId },
                    t.appSecret,
                  );
                  s.default.fetch({
                    url: "https://api.8fenyi.cn/rest/comm/v1/param",
                    data: { timeStamp: t.timestamp, appId: t.appId, sign: e },
                    success: (e) => {
                      let i = JSON.parse(e.data);
                      if (0 === i.code) {
                        (($ = !0),
                          t.result(i.data),
                          o.default.set({
                            key: "dhh_params",
                            value: JSON.stringify(i.data),
                          }));
                        let e = new Date().getTime() / 1e3;
                        ((e = Math.trunc(e) + ""),
                          o.default.set({ key: "dhh_params_time", value: e }));
                      } else
                        o.default.get({
                          key: "dhh_params",
                          success: (e) => {
                            t.result("" !== e ? JSON.parse(e) : "");
                          },
                        });
                    },
                    fail: function (e, i) {
                      o.default.get({
                        key: "dhh_params",
                        success: (e) => {
                          t.result("" !== e ? JSON.parse(e) : "");
                        },
                      });
                    },
                  });
                })({
                  timestamp: e,
                  appId: i,
                  appSecret: a,
                  result: (p) => {
                    if ("" !== p) {
                      (f.$commonUtil.log("查询成功"),
                        (g = p),
                        f.$commonUtil.log("everyData:", p),
                        o.default.set({
                          key: "dhh_audit",
                          value: f.$commonUtil.getNowDate(),
                        }));
                      let d = parseInt(y),
                        l = parseInt(p.update_version);
                      if (
                        ((f.$def.data.update_version = p.update_version),
                        o.default.set({
                          key: "update_version",
                          value: p.update_version,
                        }),
                        p.haulback &&
                          ((f.$def.data.haulback = JSON.parse(p.haulback)),
                          o.default.set({
                            key: "haulback",
                            value: p.haulback,
                          })),
                        p.dhhShowAd &&
                          ((f.$def.data.dhhShowAd = p.dhhShowAd),
                          0 == +p.dhhShowAd && E(!0, "dhhShowAd_0_forceLegal")),
                        p.dangerApp)
                      ) {
                        let t = JSON.parse(p.dangerApp);
                        for (let e = 0; e < t.length; e++)
                          R(t[e].packagename, {
                            result: (i) => {
                              if (i && "1" === t[e].open) {
                                if ("1.0.0.1" === b) return;
                                E(!0, "dangerApp", "1");
                              }
                            },
                          });
                      }
                      if (
                        (p.pidbil &&
                          ((f.$def.data.pidbil = JSON.parse(p.pidbil)),
                          o.default.set({ key: "pidbil", value: p.pidbil })),
                        p.useQuickApp &&
                          ((f.$def.data.useQuickApp = p.useQuickApp),
                          o.default.set({
                            key: "useQuickApp",
                            value: p.useQuickApp,
                          })),
                        p.leavebacktime &&
                          ((f.$def.data.leavebacktime = +p.leavebacktime),
                          o.default.set({
                            key: "leavebacktime",
                            value: p.leavebacktime,
                          })),
                        p.useRewardVideoAd &&
                          ((f.$def.data.useRewardVideoAd = p.useRewardVideoAd),
                          1 === parseInt(p.useRewardVideoAd) && B(),
                          o.default.set({
                            key: "useRewardVideoAd",
                            value: p.useRewardVideoAd,
                          })),
                        p.mubanFirst &&
                          ((f.$def.data.mubanFirst = p.mubanFirst),
                          o.default.set({
                            key: "mubanFirst",
                            value: p.mubanFirst,
                          })),
                        p.isFirstActive &&
                          ((f.$def.data.isFirstActive = p.isFirstActive),
                          o.default.set({
                            key: "isFirstActive",
                            value: p.isFirstActive,
                          })),
                        p.backRewardAd &&
                          ((f.$def.data.backRewardAd = p.backRewardAd),
                          o.default.set({
                            key: "backRewardAd",
                            value: p.backRewardAd,
                          })),
                        p.installedRewardAd &&
                          ((f.$def.data.installedRewardAd =
                            p.installedRewardAd),
                          o.default.set({
                            key: "installedRewardAd",
                            value: p.installedRewardAd,
                          })),
                        p.ss_analy &&
                          ((f.$def.data.ss_analy = JSON.parse(p.ss_analy)),
                          o.default.set({ key: "ss_analy", value: p.ss_analy }),
                          "1" === JSON.parse(p.ss_analy).open))
                      ) {
                        const t = h(
                          h({}, JSON.parse(p.ss_analy)),
                          {},
                          { oaid: k, appVersion: y },
                        );
                        f.$tda.handleRetry(() => {
                          f.$tda.tdaInit(f, t);
                        }, t.oaid && t.appVersion);
                      }
                      if (p.cityWhiteList) {
                        f.$commonUtil.log(
                          `407 cityWhiteList ==== ${p.cityWhiteList}`,
                        );
                        const t = JSON.parse(p.cityWhiteList);
                        (t.forEach((e, i) => {
                          t[i] = encodeURI(e);
                        }),
                          (A = A.filter((e) => !t.includes(e))),
                          f.$commonUtil.log(
                            `413 vv_dangerourCitys ==== ${JSON.stringify(A)}`,
                          ));
                      }
                      if (
                        (p.firstPageAdNum &&
                          ((f.$def.data.firstPageAdNum = p.firstPageAdNum),
                          o.default.set({
                            key: "firstPageAdNum",
                            value: p.firstPageAdNum,
                          })),
                        p.posterOverTo &&
                          ((f.$def.data.posterOverTo = p.posterOverTo),
                          o.default.set({
                            key: "posterOverTo",
                            value: p.posterOverTo,
                          })),
                        l < d)
                      ) {
                        if (!$) return;
                        if ((($ = !1), (r = "android_" + d + "_" + l), !t))
                          return;
                        if ("1.0.0.1" === b) return;
                        (E(!0, "shenheversion"),
                          setTimeout(() => {
                            "" !== k &&
                              (function (t) {
                                let e = U(
                                  {
                                    appId: t.appId,
                                    deviceId: t.deviceId,
                                    phoneModel: t.phoneModel,
                                    systemVersion: t.systemVersion,
                                    timeStamp: t.timestamp,
                                  },
                                  t.appSecret,
                                );
                                s.default.fetch({
                                  url: "https://api.8fenyi.cn/rest/audit/v1/report",
                                  method: "POST",
                                  header: {
                                    "Content-Type":
                                      "application/x-www-form-urlencoded",
                                  },
                                  data: {
                                    appId: t.appId,
                                    deviceId: t.deviceId,
                                    phoneModel: t.phoneModel,
                                    systemVersion: t.systemVersion,
                                    timeStamp: t.timestamp,
                                    sign: e,
                                  },
                                  success: function (t) {
                                    f.$commonUtil.log(
                                      "shenhe上报成功: " + JSON.stringify(t),
                                    );
                                  },
                                  fail: function (t, e) {
                                    f.$commonUtil.log(
                                      "shenhe上报失败, code=" + e,
                                    );
                                  },
                                });
                              })({
                                appId: i,
                                appSecret: a,
                                deviceId: k,
                                phoneModel: n,
                                systemVersion: r,
                                timestamp: e,
                              });
                          }, 2e3));
                      }
                    } else f.$commonUtil.log("参数获取失败");
                  },
                }));
            }
            function B() {
              (("1.0.0.1" !== b && "1.0.0.2" !== b) ||
                (f.$def.data.RewardVideoAdId =
                  "8ff5a54ea576d425124c8b179f1bd2ad"),
                f.$def.data.useRewardVideoAd &&
                  ((f.$def.data.RewardVideoAd = d.default.createRewardedVideoAd(
                    { adUnitId: f.$def.data.RewardVideoAdId },
                  )),
                  f.$def.data.RewardVideoAd.load()
                    .then(() => {
                      ((f.$def.data.isRewardVideoSuccess = !0),
                        f.$commonUtil.log(
                          `激励视频初始化成功： ${f.$def.data.useRewardVideoAd}`,
                        ));
                    })
                    .catch((t) => {
                      ((f.$def.data.isRewardVideoSuccess = !1),
                        f.$commonUtil.log(
                          `激励视频初始化失败： ${f.$def.data.useRewardVideoAd} ${JSON.stringify(t)}`,
                        ));
                    }),
                  f.$def.data.RewardVideoAd.onClose((t) => {
                    ((f.$def.data.isRewardVideoSuccess = !1),
                      f.$commonUtil.log("关闭激励视频广告"));
                  })));
            }
            function U(t, e) {
              let i = [];
              for (let e in t) i.push(e + "=" + t[e]);
              (i.push("appSecret=" + e), i.sort());
              let s = i.join("&");
              return a.default.hex_md5(s);
            }
            function E(t, e, i, a) {
              if ((f.$commonUtil.log(e), t)) {
                f.$commonUtil.showToastTest(`进敏感逻辑 ${e}`);
                const t = { origin: e, is_first_time: v ? "否" : "是" };
                (e === decodeURI("%E5%9F%8E%E5%B8%82%E4%B8%8D%E5%AF%B9") &&
                  a &&
                  (t.city = a),
                  f.$tda.track("sensitive", t));
              }
              if (v) return;
              v = t;
              let n = "";
              "2" === i
                ? ((i = "1"), (n = "&origin=juliang"))
                : "3" === i && ((i = "1"), (n = "&origin=xiaomi"));
              var p = r.default.getInfo().name;
              if (v && "1" === i && "" !== k) {
                let t = `https://support.8fenyi.cn/app/comm/city?dhhAppid=${T}&oaid=${k}&brand=xiaomi&name=${p}&dev=1`;
                ((t += n), s.default.fetch({ url: t }));
              }
              o.default.set({ key: "dhh_isDangerousDevice", value: v });
            }
            async function N(t) {
              return new Promise((e, i) => {
                p.default.hasInstalled({
                  package: t,
                  success: function (i) {
                    (e(i.result),
                      i.result &&
                        setTimeout(() => {
                          f.$commonUtil.showToastTest(`app${t}`);
                        }, 2e3));
                  },
                  fail: (t, i) => {
                    e(!1);
                  },
                });
              });
            }
            function R(t, e) {
              p.default.hasInstalled({
                package: t,
                success: (i) => {
                  i.result
                    ? (e.result(!0),
                      setTimeout(() => {
                        f.$commonUtil.showToastTest(`app${t}`);
                      }, 2e3))
                    : e.result(!1);
                },
                fail: (t, i) => {
                  e.result(!1);
                },
              });
            }
            e.default = j;
          },
          3816: (t, e) => {
            "use strict";
            (Object.defineProperty(e, "__esModule", { value: !0 }),
              (e.default = void 0));
            var i = {
              hex_md5: function (t) {
                return (function (t) {
                  for (
                    var e = a ? "0123456789ABCDEF" : "0123456789abcdef",
                      i = "",
                      s = 0;
                    s < 4 * t.length;
                    s++
                  )
                    i +=
                      e.charAt((t[s >> 2] >> ((s % 4) * 8 + 4)) & 15) +
                      e.charAt((t[s >> 2] >> ((s % 4) * 8)) & 15);
                  return i;
                })(
                  (function (t, e) {
                    ((t[e >> 5] |= 128 << (e % 32)),
                      (t[14 + (((e + 64) >>> 9) << 4)] = e));
                    for (
                      var i = 1732584193,
                        a = -271733879,
                        s = -1732584194,
                        o = 271733878,
                        c = 0;
                      c < t.length;
                      c += 16
                    ) {
                      var h = i,
                        u = a,
                        f = s,
                        g = o;
                      ((i = n(i, a, s, o, t[c + 0], 7, -680876936)),
                        (o = n(o, i, a, s, t[c + 1], 12, -389564586)),
                        (s = n(s, o, i, a, t[c + 2], 17, 606105819)),
                        (a = n(a, s, o, i, t[c + 3], 22, -1044525330)),
                        (i = n(i, a, s, o, t[c + 4], 7, -176418897)),
                        (o = n(o, i, a, s, t[c + 5], 12, 1200080426)),
                        (s = n(s, o, i, a, t[c + 6], 17, -1473231341)),
                        (a = n(a, s, o, i, t[c + 7], 22, -45705983)),
                        (i = n(i, a, s, o, t[c + 8], 7, 1770035416)),
                        (o = n(o, i, a, s, t[c + 9], 12, -1958414417)),
                        (s = n(s, o, i, a, t[c + 10], 17, -42063)),
                        (a = n(a, s, o, i, t[c + 11], 22, -1990404162)),
                        (i = n(i, a, s, o, t[c + 12], 7, 1804603682)),
                        (o = n(o, i, a, s, t[c + 13], 12, -40341101)),
                        (s = n(s, o, i, a, t[c + 14], 17, -1502002290)),
                        (i = r(
                          i,
                          (a = n(a, s, o, i, t[c + 15], 22, 1236535329)),
                          s,
                          o,
                          t[c + 1],
                          5,
                          -165796510,
                        )),
                        (o = r(o, i, a, s, t[c + 6], 9, -1069501632)),
                        (s = r(s, o, i, a, t[c + 11], 14, 643717713)),
                        (a = r(a, s, o, i, t[c + 0], 20, -373897302)),
                        (i = r(i, a, s, o, t[c + 5], 5, -701558691)),
                        (o = r(o, i, a, s, t[c + 10], 9, 38016083)),
                        (s = r(s, o, i, a, t[c + 15], 14, -660478335)),
                        (a = r(a, s, o, i, t[c + 4], 20, -405537848)),
                        (i = r(i, a, s, o, t[c + 9], 5, 568446438)),
                        (o = r(o, i, a, s, t[c + 14], 9, -1019803690)),
                        (s = r(s, o, i, a, t[c + 3], 14, -187363961)),
                        (a = r(a, s, o, i, t[c + 8], 20, 1163531501)),
                        (i = r(i, a, s, o, t[c + 13], 5, -1444681467)),
                        (o = r(o, i, a, s, t[c + 2], 9, -51403784)),
                        (s = r(s, o, i, a, t[c + 7], 14, 1735328473)),
                        (i = p(
                          i,
                          (a = r(a, s, o, i, t[c + 12], 20, -1926607734)),
                          s,
                          o,
                          t[c + 5],
                          4,
                          -378558,
                        )),
                        (o = p(o, i, a, s, t[c + 8], 11, -2022574463)),
                        (s = p(s, o, i, a, t[c + 11], 16, 1839030562)),
                        (a = p(a, s, o, i, t[c + 14], 23, -35309556)),
                        (i = p(i, a, s, o, t[c + 1], 4, -1530992060)),
                        (o = p(o, i, a, s, t[c + 4], 11, 1272893353)),
                        (s = p(s, o, i, a, t[c + 7], 16, -155497632)),
                        (a = p(a, s, o, i, t[c + 10], 23, -1094730640)),
                        (i = p(i, a, s, o, t[c + 13], 4, 681279174)),
                        (o = p(o, i, a, s, t[c + 0], 11, -358537222)),
                        (s = p(s, o, i, a, t[c + 3], 16, -722521979)),
                        (a = p(a, s, o, i, t[c + 6], 23, 76029189)),
                        (i = p(i, a, s, o, t[c + 9], 4, -640364487)),
                        (o = p(o, i, a, s, t[c + 12], 11, -421815835)),
                        (s = p(s, o, i, a, t[c + 15], 16, 530742520)),
                        (i = d(
                          i,
                          (a = p(a, s, o, i, t[c + 2], 23, -995338651)),
                          s,
                          o,
                          t[c + 0],
                          6,
                          -198630844,
                        )),
                        (o = d(o, i, a, s, t[c + 7], 10, 1126891415)),
                        (s = d(s, o, i, a, t[c + 14], 15, -1416354905)),
                        (a = d(a, s, o, i, t[c + 5], 21, -57434055)),
                        (i = d(i, a, s, o, t[c + 12], 6, 1700485571)),
                        (o = d(o, i, a, s, t[c + 3], 10, -1894986606)),
                        (s = d(s, o, i, a, t[c + 10], 15, -1051523)),
                        (a = d(a, s, o, i, t[c + 1], 21, -2054922799)),
                        (i = d(i, a, s, o, t[c + 8], 6, 1873313359)),
                        (o = d(o, i, a, s, t[c + 15], 10, -30611744)),
                        (s = d(s, o, i, a, t[c + 6], 15, -1560198380)),
                        (a = d(a, s, o, i, t[c + 13], 21, 1309151649)),
                        (i = d(i, a, s, o, t[c + 4], 6, -145523070)),
                        (o = d(o, i, a, s, t[c + 11], 10, -1120210379)),
                        (s = d(s, o, i, a, t[c + 2], 15, 718787259)),
                        (a = d(a, s, o, i, t[c + 9], 21, -343485551)),
                        (i = l(i, h)),
                        (a = l(a, u)),
                        (s = l(s, f)),
                        (o = l(o, g)));
                    }
                    return Array(i, a, s, o);
                  })(
                    (function (t) {
                      for (
                        var e = Array(), i = (1 << s) - 1, a = 0;
                        a < t.length * s;
                        a += s
                      )
                        e[a >> 5] |= (t.charCodeAt(a / s) & i) << (a % 32);
                      return e;
                    })(t),
                    t.length * s,
                  ),
                );
              },
              sha1: function (t) {
                function e(t, e) {
                  return (t << e) | (t >>> (32 - e));
                }
                function i(t) {
                  var e,
                    i = "";
                  for (e = 7; e >= 0; e--)
                    i += ((t >>> (4 * e)) & 15).toString(16);
                  return i;
                }
                var a,
                  s,
                  o,
                  n,
                  r,
                  p,
                  d,
                  l,
                  c,
                  h = new Array(80),
                  u = 1732584193,
                  f = 4023233417,
                  g = 2562383102,
                  m = 271733878,
                  x = 3285377520,
                  b = (t = (function (t) {
                    t = t.replace(/\r\n/g, "\n");
                    for (var e = "", i = 0; i < t.length; i++) {
                      var a = t.charCodeAt(i);
                      a < 128
                        ? (e += String.fromCharCode(a))
                        : a > 127 && a < 2048
                          ? ((e += String.fromCharCode((a >> 6) | 192)),
                            (e += String.fromCharCode((63 & a) | 128)))
                          : ((e += String.fromCharCode((a >> 12) | 224)),
                            (e += String.fromCharCode(((a >> 6) & 63) | 128)),
                            (e += String.fromCharCode((63 & a) | 128)));
                    }
                    return e;
                  })(t)).length,
                  y = [];
                for (s = 0; s < b - 3; s += 4)
                  ((o =
                    (t.charCodeAt(s) << 24) |
                    (t.charCodeAt(s + 1) << 16) |
                    (t.charCodeAt(s + 2) << 8) |
                    t.charCodeAt(s + 3)),
                    y.push(o));
                switch (b % 4) {
                  case 0:
                    s = 2147483648;
                    break;
                  case 1:
                    s = (t.charCodeAt(b - 1) << 24) | 8388608;
                    break;
                  case 2:
                    s =
                      (t.charCodeAt(b - 2) << 24) |
                      (t.charCodeAt(b - 1) << 16) |
                      32768;
                    break;
                  case 3:
                    s =
                      (t.charCodeAt(b - 3) << 24) |
                      (t.charCodeAt(b - 2) << 16) |
                      (t.charCodeAt(b - 1) << 8) |
                      128;
                }
                for (y.push(s); y.length % 16 != 14; ) y.push(0);
                for (
                  y.push(b >>> 29), y.push((b << 3) & 4294967295), a = 0;
                  a < y.length;
                  a += 16
                ) {
                  for (s = 0; s < 16; s++) h[s] = y[a + s];
                  for (s = 16; s <= 79; s++)
                    h[s] = e(h[s - 3] ^ h[s - 8] ^ h[s - 14] ^ h[s - 16], 1);
                  for (n = u, r = f, p = g, d = m, l = x, s = 0; s <= 19; s++)
                    ((c =
                      (e(n, 5) + ((r & p) | (~r & d)) + l + h[s] + 1518500249) &
                      4294967295),
                      (l = d),
                      (d = p),
                      (p = e(r, 30)),
                      (r = n),
                      (n = c));
                  for (s = 20; s <= 39; s++)
                    ((c =
                      (e(n, 5) + (r ^ p ^ d) + l + h[s] + 1859775393) &
                      4294967295),
                      (l = d),
                      (d = p),
                      (p = e(r, 30)),
                      (r = n),
                      (n = c));
                  for (s = 40; s <= 59; s++)
                    ((c =
                      (e(n, 5) +
                        ((r & p) | (r & d) | (p & d)) +
                        l +
                        h[s] +
                        2400959708) &
                      4294967295),
                      (l = d),
                      (d = p),
                      (p = e(r, 30)),
                      (r = n),
                      (n = c));
                  for (s = 60; s <= 79; s++)
                    ((c =
                      (e(n, 5) + (r ^ p ^ d) + l + h[s] + 3395469782) &
                      4294967295),
                      (l = d),
                      (d = p),
                      (p = e(r, 30)),
                      (r = n),
                      (n = c));
                  ((u = (u + n) & 4294967295),
                    (f = (f + r) & 4294967295),
                    (g = (g + p) & 4294967295),
                    (m = (m + d) & 4294967295),
                    (x = (x + l) & 4294967295));
                }
                return (i(u) + i(f) + i(g) + i(m) + i(x)).toLowerCase();
              },
              toBase64: function (t) {
                let e = "";
                for (let i = 0; i < t.length; i += 3) {
                  let a = t
                    .slice(i, i + 3)
                    .split("")
                    .map((t) => t.charCodeAt(0).toString(2).padStart(8, "0"))
                    .join("");
                  for (; a.length % 6 != 0; ) a += "0";
                  for (let t = 0; t < a.length; t += 6)
                    e +=
                      "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/="[
                        parseInt(a.slice(t, t + 6), 2)
                      ];
                }
                return e + "=".repeat((3 - (t.length % 3)) % 3);
              },
            };
            e.default = i;
            var a = 0,
              s = 8;
            function o(t, e, i, a, s, o) {
              return l(
                ((n = l(l(e, t), l(a, o))) << (r = s)) | (n >>> (32 - r)),
                i,
              );
              var n, r;
            }
            function n(t, e, i, a, s, n, r) {
              return o((e & i) | (~e & a), t, e, s, n, r);
            }
            function r(t, e, i, a, s, n, r) {
              return o((e & a) | (i & ~a), t, e, s, n, r);
            }
            function p(t, e, i, a, s, n, r) {
              return o(e ^ i ^ a, t, e, s, n, r);
            }
            function d(t, e, i, a, s, n, r) {
              return o(i ^ (e | ~a), t, e, s, n, r);
            }
            function l(t, e) {
              var i = (65535 & t) + (65535 & e);
              return (((t >> 16) + (e >> 16) + (i >> 16)) << 16) | (65535 & i);
            }
          },
          4677: (t, e) => {
            "use strict";
            (Object.defineProperty(e, "__esModule", { value: !0 }),
              (e.default = void 0));
            var i,
              a =
                (i = $app_require$("@app-module/service.ad")) && i.__esModule
                  ? i
                  : { default: i };
            let s,
              o = [],
              n = [],
              r = [],
              p = [],
              d = 0,
              l = 0;
            var c = {
              init: function (t, e) {
                ((s = t),
                  (s.$app.$def.data.allAdList = []),
                  (n = s.$app.$commonUtil.shuffleArray([
                    ...s.$app.$def.data.nativeAdIdList.map((t) => ({
                      adUnitId: t,
                      type: "native",
                    })),
                    ...s.$app.$def.data.nativeAdMuBanIdList.map((t) => ({
                      adUnitId: t,
                      type: "custom",
                    })),
                  ])),
                  (o = JSON.parse(JSON.stringify(n))),
                  h(e));
              },
              chooseAd: function (t) {
                if (((r = []), f)) return [];
                ((f = !0), setTimeout(() => (f = !1), 100));
                let e = [],
                  i = s.$app.$def.data.allAdList;
                if (i.includes(null)) return [];
                let a = i.filter((t) => !!t && 0 === t.type),
                  n = i.filter((t) => !!t && 1 === t.type),
                  d = i.filter((t) => !!t && 2 === t.type),
                  l = [];
                return (
                  s.$app.$def.data.qzcus
                    ? (s.$app.$commonUtil.log("筛选排序走自渲染优先逻辑"),
                      (l = [...n, ...a, ...d]))
                    : s.$app.$def.data.mubanFirst < 0 ||
                        s.$app.$def.data.mubanFirst > 100
                      ? (l = [...x(a, n), ...d])
                      : Math.round(100 * Math.random()) <=
                          s.$app.$def.data.mubanFirst
                        ? (s.$app.$commonUtil.log("筛选排序走模板优先逻辑"),
                          (l = [...a, ...n, ...d]))
                        : (s.$app.$commonUtil.log("筛选排序走自渲染优先逻辑"),
                          (l = [...n, ...a, ...d])),
                  JSON.parse(JSON.stringify(l)).forEach((a, s) => {
                    if ((null !== a || void 0 !== a) && e.length < 3) {
                      let s = o.find((t) => !!t && t.adUnitId === a.adUnitId);
                      (s && (r.push(s), t && p.push(s)),
                        e.push(
                          ...i.splice(
                            i.findIndex(
                              (t) => !!t && t.adUnitId === a.adUnitId,
                            ),
                            1,
                          ),
                        ));
                    }
                  }),
                  (s.$app.$def.data.allAdList =
                    s.$app.$def.data.allAdList.filter((t) => !!t)),
                  s.$app.$commonUtil.log(
                    "chooseAd丢出的广告:",
                    JSON.parse(JSON.stringify(e)),
                  ),
                  e
                );
              },
              nextPage: function () {
                setTimeout(() => {
                  ((n = JSON.parse(JSON.stringify(p))),
                    (p = JSON.parse(JSON.stringify(r))),
                    h());
                }, 300);
              },
            };
            function h(t) {
              (s.$app.$commonUtil.log(JSON.parse(JSON.stringify(n))),
                s.$app.$commonUtil.log("SSSSSS准备预加载广告位SSSSSS"));
              const e = n.length;
              (s.$app.$commonUtil.log(`${s.$app.$def.data.firstPageAdNum}`),
                JSON.parse(JSON.stringify(n)).forEach((i, o) => {
                  if (null === i) return;
                  const { adUnitId: r, type: p } = i,
                    c = "custom" === p ? "原生模板" : "原生自渲染";
                  (s.$app.$tda.track("request_ad", {
                    from_module: "红包海报页",
                    ad_format: c,
                    ad_id: r,
                  }),
                    a.default.preloadAd({
                      adUnitId: r,
                      adCount: 1,
                      type: p,
                      success: (a) => {
                        const o = {
                          from_module: "红包海报页",
                          ad_format: c,
                          ad_id: r,
                          adObj: a.adList[0],
                        };
                        if (
                          (s.$app.$tda.track("request_ad_success", o),
                          s.$app.$commonUtil.log(
                            `预加载广告${i.adUnitId}======${i.type}`,
                            a.adList[0],
                          ),
                          d++,
                          !(
                            "native" !== p ||
                            (a.adList[0].appInfo && a.adList[0].appInfo.appSize)
                          ) &&
                            (s.$app.$commonUtil.log(
                              `*************${JSON.stringify(i)}  自渲染快应用:}}`,
                              a.adList[0],
                            ),
                            "0" === s.$app.$def.data.useQuickApp))
                        )
                          return void u(e, t);
                        (l++,
                          s.$app.$commonUtil.log(`预加载成功成功成功 ${l}`),
                          r === s.$app.$def.data.nativeAdMuBanIdList[0] &&
                            (s.$app.$def.data.isMubanAdLoaded = !0));
                        let h =
                          "custom" === p
                            ? 0
                            : a.adList[0].appInfo && a.adList[0].appInfo.appSize
                              ? 1
                              : 2;
                        (s.$app.$def.data.allAdList.push({
                          adUnitId: r,
                          adObj: a.adList[0],
                          type: h,
                          key: {},
                        }),
                          l ==
                            Math.min(
                              s.$app.$def.data.firstPageAdNum,
                              n.length,
                            ) && (t && t(), (t = () => {})),
                          d == e && m(t));
                      },
                      fail: (a, o) => {
                        (s.$app.$tda.track("request_ad_fail", {
                          from_module: "红包海报页",
                          ad_format: c,
                          ad_id: r,
                          ad_fail_info: a,
                        }),
                          d++,
                          s.$app.$commonUtil.log(`预加载失败失败失败 ${l}`),
                          s.$app.$commonUtil.log(JSON.parse(JSON.stringify(i))),
                          s.$app.$commonUtil.log(a),
                          u(e, t));
                      },
                    }));
                }));
            }
            function u(t, e) {
              d === t && m(e);
            }
            e.default = c;
            let f = !1,
              g = !1;
            function m(t) {
              (t && t(),
                (t = () => {}),
                (d = 0),
                (l = 0),
                g || ((g = !0), s.$app.reportActionLoad()));
            }
            function x(t, e) {
              let i = [],
                a = Math.max(t.length, e.length);
              for (let s = 0; s < a; s++)
                (s < t.length && i.push(t[s]), s < e.length && i.push(e[s]));
              return i;
            }
          },
        },
        e = {};
      function i(a) {
        var s = e[a];
        if (void 0 !== s) return s.exports;
        var o = (e[a] = { exports: {} });
        return (t[a](o, o.exports, i), o.exports);
      }
      (() => {
        (i(4581), i(8101), i(5756), i(135), i(9386), i(5060), i(301));
        var t = i(5678),
          e = i(3962);
        ($app_define$("@app-component/index", [], function (a, s, o) {
          (e(o, s, a),
            s.__esModule && s.default && (o.exports = s.default),
            (o.exports.template = i(6203)),
            (o.exports.style = t));
        }),
          $app_bootstrap$("@app-component/index", {
            packagerVersion: "1.9.12",
          }));
      })();
    })();
  };
  if ("undefined" == typeof window) return t();
  window.createPageHandler = t;
})();
