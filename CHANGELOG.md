# Changelog

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [UNRELEASED]

### Dependencies
- Bump `rust-toolchain` from 1.100.1 to 1.101.0 ([#1216](https://github.com/vbrandl/hoc/pull/1216))
- Bump `thiserror` from 2.0.24 to 2.0.27 ([#1217](https://github.com/vbrandl/hoc/pull/1217), [#1219](https://github.com/vbrandl/hoc/pull/1219))
- Bump `tokio` from 1.55.0 to 1.55.1 ([#1217](https://github.com/vbrandl/hoc/pull/1217))
- Bump `rust-toolchain` from 1.100.1 to 1.101.0 ([#1216](https://github.com/vbrandl/hoc/pull/1216))
- Bump `nixpkgs` from `23bf328` to `08188e7` ([#1218](https://github.com/vbrandl/hoc/pull/1218))
- Bump `rust-overlay` from `cbb147b` to `59def1d` ([#1218](https://github.com/vbrandl/hoc/pull/1218))

## [1.17.0] 2026-12-23

### Security

- Fix [RUSTSEC-2026-0706](https://rustsec.org/advisories/RUSTSEC-2026-0706.html) ([#1213](https://github.com/vbrandl/hoc/pull/1213), [#1214](https://github.com/vbrandl/hoc/pull/1214))

### Dependencies
- Bump `alpine` from 3.24.4 to 3.25.1 ([#1206](https://github.com/vbrandl/hoc/pull/1206), [#1212](https://github.com/vbrandl/hoc/pull/1212))
- Bump `nixpkgs` from `e713fda` to `a349d4b` ([#1207](https://github.com/vbrandl/hoc/pull/1207), [#1210](https://github.com/vbrandl/hoc/pull/1210))
- Bump `rust-overlay` from `b444040` to `620b6d1` ([#1207](https://github.com/vbrandl/hoc/pull/1207), [#1210](https://github.com/vbrandl/hoc/pull/1210))
- Bump `alpine` from 3.24.4 to 3.25.0 ([#1206](https://github.com/vbrandl/hoc/pull/1206))
- Bump `jiff` from 1.1.0 to 1.1.1 ([#1209](https://github.com/vbrandl/hoc/pull/1209))
- Bump `serde` from 1.0.229 to 1.0.230 ([#1209](https://github.com/vbrandl/hoc/pull/1209))
- Bump `tokio` from 1.54.1 to 1.54.2 ([#1209](https://github.com/vbrandl/hoc/pull/1209))
- Bump `hyper-util` from 0.1.21 to 0.1.22 ([#1209](https://github.com/vbrandl/hoc/pull/1209))
- Bump `tracing` from 0.1.44 to 0.1.45 ([#1211](https://github.com/vbrandl/hoc/pull/1211))
- Bump `tracing-subscriber` from 0.3.23 to 0.3.24 ([#1211](https://github.com/vbrandl/hoc/pull/1211))

## [1.16.0] 2026-12-07

### Security

- Fix [RUSTSEC-2026-0418](https://rustsec.org/advisories/RUSTSEC-2026-0418.html) ([#1170](https://github.com/vbrandl/hoc/pull/1170))
- Fix [RUSTSEC-2026-0649](https://rustsec.org/advisories/RUSTSEC-2026-0649.html) ([#1202](https://github.com/vbrandl/hoc/issues/1202), [#1204](https://github.com/vbrandl/hoc/pull/1204))
- Fix [RUSTSEC-2026-0650](https://rustsec.org/advisories/RUSTSEC-2026-0650.html) ([#1203](https://github.com/vbrandl/hoc/issues/1203), [#1204](https://github.com/vbrandl/hoc/pull/1204))

### Dependencies
- Bump `docker/login-action` from 4.6.0 to 4.8.0 ([#1166](https://github.com/vbrandl/hoc/pull/1166), [#1174](https://github.com/vbrandl/hoc/pull/1174))
- Bump `alpine` from 3.24.2 to 3.24.4 ([#1167](https://github.com/vbrandl/hoc/pull/1167), [#1176](https://github.com/vbrandl/hoc/pull/1176))
- Bump `docker/login-action` from 4.6.0 to 4.7.0 ([#1166](https://github.com/vbrandl/hoc/pull/1166))
- Bump `nixpkgs` from `fe13242` to `e713fda` ([#1168](https://github.com/vbrandl/hoc/pull/1168), [#1171](https://github.com/vbrandl/hoc/pull/1171), [#1177](https://github.com/vbrandl/hoc/pull/1177), [#1184](https://github.com/vbrandl/hoc/pull/1184), [#1197](https://github.com/vbrandl/hoc/pull/1197), [#1200](https://github.com/vbrandl/hoc/pull/1200))
- Bump `rust-overlay` from `550547c` to `b444040` ([#1168](https://github.com/vbrandl/hoc/pull/1168), [#1171](https://github.com/vbrandl/hoc/pull/1171), [#1177](https://github.com/vbrandl/hoc/pull/1177), [#1184](https://github.com/vbrandl/hoc/pull/1184), [#1197](https://github.com/vbrandl/hoc/pull/1197), [#1200](https://github.com/vbrandl/hoc/pull/1200))
- Bump `jiff` from 0.2.38 to 1.1.0 ([#1172](https://github.com/vbrandl/hoc/pull/1172), [#1175](https://github.com/vbrandl/hoc/pull/1175), [#1178](https://github.com/vbrandl/hoc/pull/1178), [#1180](https://github.com/vbrandl/hoc/pull/1180), [#1201](https://github.com/vbrandl/hoc/pull/1201))
- Bump `mime` from 0.3.17 to 0.3.18 ([#1173](https://github.com/vbrandl/hoc/pull/1173))
- Bump `flake-utils` from `b7a79d3` to `cd48955` ([#1177](https://github.com/vbrandl/hoc/pull/1177), [#1184](https://github.com/vbrandl/hoc/pull/1184))
- Bump `rust-toolchain` from 1.99.1 to 1.100.1 ([#1179](https://github.com/vbrandl/hoc/pull/1179), [#1199](https://github.com/vbrandl/hoc/pull/1199))
- Bump `vergen-gix` from 10.0.3 to 10.0.4 ([#1194](https://github.com/vbrandl/hoc/pull/1194))
- Bump `gix-glob` from 0.29.1 to 0.30.0 ([#1196](https://github.com/vbrandl/hoc/pull/1196))

## [1.15.0] 2026-10-25

### Security

- Fix [RUSTSEC-2026-0382](https://rustsec.org/advisories/RUSTSEC-2026-0382.html)/[CVE-2026-111943](https://www.cve.org/CVERecord?id=CVE-2026-111943) and [RUSTSEC-2026-0383](https://rustsec.org/advisories/RUSTSEC-2026-0383.html) ([#1164](https://github.com/vbrandl/hoc/pull/1164))

### Dependencies
- Bump `nixpkgs` from `4975466` to `fe13242` ([#1151](https://github.com/vbrandl/hoc/pull/1151), [#1155](https://github.com/vbrandl/hoc/pull/1155), [#1159](https://github.com/vbrandl/hoc/pull/1159), [#1163](https://github.com/vbrandl/hoc/pull/1163))
- Bump `rust-overlay` from `ed34466` to `550547c` ([#1151](https://github.com/vbrandl/hoc/pull/1151), [#1155](https://github.com/vbrandl/hoc/pull/1155), [#1159](https://github.com/vbrandl/hoc/pull/1159), [#1163](https://github.com/vbrandl/hoc/pull/1163))
- Bump `rust-toolchain` from 1.98.1 to 1.99.1 ([#1152](https://github.com/vbrandl/hoc/pull/1152), [#1160](https://github.com/vbrandl/hoc/pull/1160))
- Bump `rust-overlay` from `ed34466` to `3f4df21` ([#1151](https://github.com/vbrandl/hoc/pull/1151))
- Bump `config` from 0.15.26 to 0.15.27 ([#1153](https://github.com/vbrandl/hoc/pull/1153))
- Bump `tokio` from 1.53.1 to 1.53.2 ([#1154](https://github.com/vbrandl/hoc/pull/1154))
- Bump `jiff` from 0.2.37 to 0.2.38 ([#1156](https://github.com/vbrandl/hoc/pull/1156))
- Bump `gix-glob` from 0.28.0 to 0.29.0 ([#1157](https://github.com/vbrandl/hoc/pull/1157))
- Bump `serde_json` from 1.0.151 to 1.0.153 ([#1158](https://github.com/vbrandl/hoc/pull/1158))
- Bump `flake-utils` from `11707dc` to `b7a79d3` ([#1163](https://github.com/vbrandl/hoc/pull/1163))

## [1.14.0] 2026-10-01

### Changes

- Link to homepage in the footer, thanks [@hazzuk](https://github.com/hazzuk) ([#1140](https://github.com/vbrandl/hoc/pull/1140), [#1148](https://github.com/vbrandl/hoc/pull/1148))

### Dependencies

- Bump `gix-glob` from 0.27.1 to 0.28.0 ([#1149](https://github.com/vbrandl/hoc/pull/1149))

## [1.13.0] 2026-09-28

### Security

- Fix [RUSTSEC-2026-0306](https://rustsec.org/advisories/RUSTSEC-2026-0306.html) ([#1143](https://github.com/vbrandl/hoc/issues/1143), [#1146](https://github.com/vbrandl/hoc/pull/1146))

### Chores

- Updte dependency locks (cargo) ([#1146](https://github.com/vbrandl/hoc/pull/1146))

### Dependencies
- Bump `config` from 0.15.25 to 0.15.26 ([#1145](https://github.com/vbrandl/hoc/pull/1145))
- Bump `nixpkgs` from `ef34387` to `4975466` ([#1144](https://github.com/vbrandl/hoc/pull/1144))
- Bump `rust-overlay` from `89e99bf` to `ed34466` ([#1144](https://github.com/vbrandl/hoc/pull/1144))
- Bump `config` from 0.15.25 to 0.15.26 ([#1145](https://github.com/vbrandl/hoc/pull/1145))
- Bump `alpine` from 3.24.1 to 3.24.2 ([#1142](https://github.com/vbrandl/hoc/pull/1142))

## [1.12.0] 2026-09-15

### Security

- Fix [RUSTSEC-2026-0285](https://rustsec.org/advisories/RUSTSEC-2026-0285.html)/[GHSA-2mjx-qc3c-rqvc](https://github.com/rustls/rustls/security/advisories/GHSA-2mjx-qc3c-rqvc) ([#1136](https://github.com/vbrandl/hoc/issues/1136), [#1137](https://github.com/vbrandl/hoc/pull/1137))

### Chores

- Update dependency locks (cargo and nix) ([#1137](https://github.com/vbrandl/hoc/pull/1137))
- Better CI caching and minor cleanup ([#1138](https://github.com/vbrandl/hoc/pull/1138))

### Dependencies
- Bump `rust-overlay` from `83a17eb` to `ca7f624` ([#1069](https://github.com/vbrandl/hoc/pull/1069), [#1072](https://github.com/vbrandl/hoc/pull/1072), [#1075](https://github.com/vbrandl/hoc/pull/1075), [#1079](https://github.com/vbrandl/hoc/pull/1079), [#1082](https://github.com/vbrandl/hoc/pull/1082), [#1084](https://github.com/vbrandl/hoc/pull/1084), [#1088](https://github.com/vbrandl/hoc/pull/1088), [#1097](https://github.com/vbrandl/hoc/pull/1097), [#1103](https://github.com/vbrandl/hoc/pull/1103), [#1106](https://github.com/vbrandl/hoc/pull/1106), [#1109](https://github.com/vbrandl/hoc/pull/1109), [#1114](https://github.com/vbrandl/hoc/pull/1114), [#1117](https://github.com/vbrandl/hoc/pull/1117), [#1120](https://github.com/vbrandl/hoc/pull/1120), [#1123](https://github.com/vbrandl/hoc/pull/1123), [#1126](https://github.com/vbrandl/hoc/pull/1126), [#1129](https://github.com/vbrandl/hoc/pull/1129), [#1134](https://github.com/vbrandl/hoc/pull/1134))
- Bump `nixpkgs` from `da5ad66` to `dc5d91f` ([#1068](https://github.com/vbrandl/hoc/pull/1068), [#1076](https://github.com/vbrandl/hoc/pull/1076), [#1078](https://github.com/vbrandl/hoc/pull/1078), [#1082](https://github.com/vbrandl/hoc/pull/1082), [#1088](https://github.com/vbrandl/hoc/pull/1088), [#1103](https://github.com/vbrandl/hoc/pull/1103), [#1106](https://github.com/vbrandl/hoc/pull/1106), [#1109](https://github.com/vbrandl/hoc/pull/1109), [#1114](https://github.com/vbrandl/hoc/pull/1114), [#1117](https://github.com/vbrandl/hoc/pull/1117), [#1120](https://github.com/vbrandl/hoc/pull/1120), [#1123](https://github.com/vbrandl/hoc/pull/1123), [#1126](https://github.com/vbrandl/hoc/pull/1126), [#1129](https://github.com/vbrandl/hoc/pull/1129), [#1134](https://github.com/vbrandl/hoc/pull/1134))
- Bump `rust-overlay` from `83a17eb` to `672fa5f` ([#1069](https://github.com/vbrandl/hoc/pull/1069))
- Bump `serde_json` from 1.0.149 to 1.0.151 ([#1070](https://github.com/vbrandl/hoc/pull/1070), [#1113](https://github.com/vbrandl/hoc/pull/1113))
- Bump `jiff` from 0.2.24 to 0.2.35 ([#1073](https://github.com/vbrandl/hoc/pull/1073), [#1074](https://github.com/vbrandl/hoc/pull/1074), [#1091](https://github.com/vbrandl/hoc/pull/1091), [#1100](https://github.com/vbrandl/hoc/pull/1100), [#1105](https://github.com/vbrandl/hoc/pull/1105), [#1113](https://github.com/vbrandl/hoc/pull/1113), [#1116](https://github.com/vbrandl/hoc/pull/1116))
- Bump `rust-toolchain` from 1.95.0 to 1.98.1 ([#1077](https://github.com/vbrandl/hoc/pull/1077), [#1102](https://github.com/vbrandl/hoc/pull/1102), [#1107](https://github.com/vbrandl/hoc/pull/1107), [#1111](https://github.com/vbrandl/hoc/pull/1111), [#1127](https://github.com/vbrandl/hoc/pull/1127), [#1132](https://github.com/vbrandl/hoc/pull/1132))
- Bump `gix-glob` from 0.26.0 to 0.27.0 ([#1074](https://github.com/vbrandl/hoc/pull/1074), [#1115](https://github.com/vbrandl/hoc/pull/1115))
- Bump `<code>jiff-sqlx</code>` to use ([#1074](https://github.com/vbrandl/hoc/pull/1074))
- Bump `reqwest` from 0.13.3 to 0.13.5 ([#1074](https://github.com/vbrandl/hoc/pull/1074), [#1135](https://github.com/vbrandl/hoc/pull/1135))
- Bump `vergen-gix` from 9.1.0 to 10.0.3 ([#1080](https://github.com/vbrandl/hoc/pull/1080), [#1096](https://github.com/vbrandl/hoc/pull/1096), [#1121](https://github.com/vbrandl/hoc/pull/1121), [#1131](https://github.com/vbrandl/hoc/pull/1131))
- Bump `alpine` from 3.23.4 to 3.24.1 ([#1083](https://github.com/vbrandl/hoc/pull/1083), [#1087](https://github.com/vbrandl/hoc/pull/1087))
- Bump `tower-http` from 0.6.11 to 0.7.1 ([#1085](https://github.com/vbrandl/hoc/pull/1085), [#1131](https://github.com/vbrandl/hoc/pull/1131))
- Bump `config` from 0.15.23 to 0.15.25 ([#1086](https://github.com/vbrandl/hoc/pull/1086), [#1100](https://github.com/vbrandl/hoc/pull/1100))
- Bump `actions/checkout` from 6 to 7 ([#1090](https://github.com/vbrandl/hoc/pull/1090))
- Bump `bytes` from 1.11.1 to 1.12.1 ([#1089](https://github.com/vbrandl/hoc/pull/1089), [#1105](https://github.com/vbrandl/hoc/pull/1105))
- Bump `actions/cache` from 5 to 6 ([#1095](https://github.com/vbrandl/hoc/pull/1095))
- Bump `anyhow` from 1.0.102 to 1.0.104 ([#1098](https://github.com/vbrandl/hoc/pull/1098), [#1113](https://github.com/vbrandl/hoc/pull/1113))
- Bump `crossbeam-queue` from 0.3.12 to 0.3.14 ([#1105](https://github.com/vbrandl/hoc/pull/1105), [#1133](https://github.com/vbrandl/hoc/pull/1133))
- Bump `tokio` from 1.52.3 to 1.53.1 ([#1110](https://github.com/vbrandl/hoc/pull/1110), [#1113](https://github.com/vbrandl/hoc/pull/1113))
- Bump `http-body-util` from 0.1.3 to 0.1.5 ([#1110](https://github.com/vbrandl/hoc/pull/1110), [#1124](https://github.com/vbrandl/hoc/pull/1124))
- Bump `futures` from 0.3.32 to 0.3.34 ([#1113](https://github.com/vbrandl/hoc/pull/1113), [#1124](https://github.com/vbrandl/hoc/pull/1124))
- Bump `serde` from 1.0.228 to 1.0.229 ([#1113](https://github.com/vbrandl/hoc/pull/1113))
- Bump `thiserror` from 2.0.18 to 2.0.20 ([#1113](https://github.com/vbrandl/hoc/pull/1113), [#1122](https://github.com/vbrandl/hoc/pull/1122))
- Bump `docker/login-action` from 4 to 4.6.0 ([#1118](https://github.com/vbrandl/hoc/pull/1118), [#1119](https://github.com/vbrandl/hoc/pull/1119))

## [1.11.0] 2026-05-19

### Dependencies
- Bump `nixpkgs` from `4bd9165` to `da5ad66` ([#1048](https://github.com/vbrandl/hoc/pull/1048), [#1054](https://github.com/vbrandl/hoc/pull/1054), [#1058](https://github.com/vbrandl/hoc/pull/1058), [#1061](https://github.com/vbrandl/hoc/pull/1061))
- Bump `rust-overlay` from `62e3b8a` to `83a17eb` ([#1049](https://github.com/vbrandl/hoc/pull/1049), [#1053](https://github.com/vbrandl/hoc/pull/1053), [#1059](https://github.com/vbrandl/hoc/pull/1059), [#1062](https://github.com/vbrandl/hoc/pull/1062))
- Bump `nixpkgs` from `4bd9165` to `b12141e` ([#1048](https://github.com/vbrandl/hoc/pull/1048))
- Bump `gix-glob` from 0.24.0 to 0.26.0 ([#1052](https://github.com/vbrandl/hoc/pull/1052))
- Bump `tokio` from 1.52.1 to 1.52.3 ([#1055](https://github.com/vbrandl/hoc/pull/1055), [#1060](https://github.com/vbrandl/hoc/pull/1060))
- Bump `tower-http` from 0.6.8 to 0.6.11 ([#1056](https://github.com/vbrandl/hoc/pull/1056), [#1057](https://github.com/vbrandl/hoc/pull/1057), [#1065](https://github.com/vbrandl/hoc/pull/1065))
- Bump `config` from 0.15.22 to 0.15.23 ([#1063](https://github.com/vbrandl/hoc/pull/1063))
- Bump `dashmap` from 6.1.0 to 6.2.1 ([#1064](https://github.com/vbrandl/hoc/pull/1064))
- Bump `git2` from 0.20.4 to 0.21.0 ([#1066](https://github.com/vbrandl/hoc/pull/1066))
- Bump `reqwest` from 0.12.28 to 0.13.3 ([#1066](https://github.com/vbrandl/hoc/pull/1066))

## [1.10.0] 2026-04-20

### Dependencies
- Bump `rust-overlay` from `962a093` to `62e3b8a` ([#1036](https://github.com/vbrandl/hoc/pull/1036), [#1043](https://github.com/vbrandl/hoc/pull/1043))
- Bump `nixpkgs` from `8110df5` to `4bd9165` ([#1037](https://github.com/vbrandl/hoc/pull/1037), [#1044](https://github.com/vbrandl/hoc/pull/1044))
- Bump `rust-overlay` from `962a093` to `573a61f` ([#1036](https://github.com/vbrandl/hoc/pull/1036))
- Bump `alpine` from 3.23.3 to 3.23.4 ([#1040](https://github.com/vbrandl/hoc/pull/1040))
- Bump `rust-toolchain` from 1.94.1 to 1.95.0 ([#1045](https://github.com/vbrandl/hoc/pull/1045))
- Update transitive dependencies ([#1046](https://github.com/vbrandl/hoc/pull/1046))

## [1.9.0] 2026-04-13

### Changes

- Update nix flake using dependabot ([#1035](https://github.com/vbrandl/hoc/pull/1035))

### Dependencies
- Update `flake.lock` ([#1023](https://github.com/vbrandl/hoc/pull/1023))
- Update `Cargo.lock` and fix [RUSTSEC-2026-0037](https://rustsec.org/advisories/RUSTSEC-2026-0037.html) ([#1023](https://github.com/vbrandl/hoc/pull/1023))
- Bump `tempfile` from 3.26.0 to 3.27.0 ([#1024](https://github.com/vbrandl/hoc/pull/1024))
- Bump `config` from 0.15.19 to 0.15.22 ([#1025](https://github.com/vbrandl/hoc/pull/1025), [#1027](https://github.com/vbrandl/hoc/pull/1027))
- Bump `tracing-subscriber` from 0.3.22 to 0.3.23 ([#1027](https://github.com/vbrandl/hoc/pull/1027))
- Bump `rustls-webpki` from 0.103.9 to 0.103.10 ([#1029](https://github.com/vbrandl/hoc/pull/1029))
- Bump `rust-toolchain` from 1.94.0 to 1.94.1 ([#1030](https://github.com/vbrandl/hoc/pull/1030))
- Bump `tokio` from 1.50.0 to 1.51.1 ([#1032](https://github.com/vbrandl/hoc/pull/1032), [#1033](https://github.com/vbrandl/hoc/pull/1033))

## [1.8.0] 2026-03-09

### Dependencies
- Bump `serde_json` from 1.0.147 to 1.0.149 ([#975](https://github.com/vbrandl/hoc/pull/975), [#979](https://github.com/vbrandl/hoc/pull/979))
- Update `Cargo.lock` and `flake.lock` ([#977](https://github.com/vbrandl/hoc/pull/977))
- Bump `jiff` from 0.2.17 to 0.2.23 ([#978](https://github.com/vbrandl/hoc/pull/978), [#999](https://github.com/vbrandl/hoc/pull/999), [#1002](https://github.com/vbrandl/hoc/pull/1002), [#1010](https://github.com/vbrandl/hoc/pull/1010), [#1014](https://github.com/vbrandl/hoc/pull/1014), [#1016](https://github.com/vbrandl/hoc/pull/1016))
- Update `Cargo.lock` and `flake.lock` ([#977](https://github.com/vbrandl/hoc/pull/977))
- Bump `vergen-gix` from 1.0.9 to 9.1.0 ([#981](https://github.com/vbrandl/hoc/pull/981))
- Bump `thiserror` from 2.0.17 to 2.0.18 ([#980](https://github.com/vbrandl/hoc/pull/980))
- Bump `gix-glob` from 0.23.0 to 0.24.0 ([#984](https://github.com/vbrandl/hoc/pull/984))
- Bump `rust-toolchain` from 1.92.0 to 1.94.0 ([#985](https://github.com/vbrandl/hoc/pull/985), [#1003](https://github.com/vbrandl/hoc/pull/1003), [#1020](https://github.com/vbrandl/hoc/pull/1020))
- Bump `alpine` from 3.23.2 to 3.23.3 ([#986](https://github.com/vbrandl/hoc/pull/986))
- Bump `bytes` from 1.11.0 to 1.11.1 ([#991](https://github.com/vbrandl/hoc/pull/991))
- Bump `git2` from 0.20.3 to 0.20.4 ([#994](https://github.com/vbrandl/hoc/pull/994))
- Bump `time` from 0.3.45 to 0.3.47 ([#996](https://github.com/vbrandl/hoc/pull/996))
- Bump `anyhow` from 1.0.100 to 1.0.102 ([#997](https://github.com/vbrandl/hoc/pull/997), [#1007](https://github.com/vbrandl/hoc/pull/1007))
- Bump `hyper-util` from 0.1.19 to 0.1.20 ([#997](https://github.com/vbrandl/hoc/pull/997))
- Bump `tempfile` from 3.24.0 to 3.26.0 ([#1000](https://github.com/vbrandl/hoc/pull/1000), [#1010](https://github.com/vbrandl/hoc/pull/1010))
- Bump `futures` from 0.3.31 to 0.3.32 ([#1005](https://github.com/vbrandl/hoc/pull/1005))
- Bump `actions/attest-build-provenance` from 3 to 4 ([#1012](https://github.com/vbrandl/hoc/pull/1012))
- Bump `tokio` from 1.49.0 to 1.50.0 ([#1016](https://github.com/vbrandl/hoc/pull/1016))
- Bump `docker/login-action` from 3 to 4 ([#1017](https://github.com/vbrandl/hoc/pull/1017))
- Bump `docker/build-push-action` from 6 to 7 ([#1018](https://github.com/vbrandl/hoc/pull/1018))
- Bump `docker/metadata-action` from 5 to 6 ([#1019](https://github.com/vbrandl/hoc/pull/1019))

## [1.7.0] 2025-12-25

### Documentation

- Update `README.md` to clarify change from `actix-web` to `axum` (thanks to @hongbo-miao) ([#971](https://github.com/vbrandl/hoc/pull/971))

### Dependencies
- Bump `actions/checkout` from 5 to 6 ([#955](https://github.com/vbrandl/hoc/pull/955))
- Bump `tower-http` from 0.6.6 to 0.6.8 ([#956](https://github.com/vbrandl/hoc/pull/956), [#961](https://github.com/vbrandl/hoc/pull/961))
- Bump `actions/checkout` from 5 to 6 ([#955](https://github.com/vbrandl/hoc/pull/955))
- Bump `tracing` from 0.1.41 to 0.1.44 ([#958](https://github.com/vbrandl/hoc/pull/958), [#965](https://github.com/vbrandl/hoc/pull/965))
- Bump `tracing-subscriber` from 0.3.20 to 0.3.22 ([#958](https://github.com/vbrandl/hoc/pull/958))
- Bump `hyper-util` from 0.1.18 to 0.1.19 ([#958](https://github.com/vbrandl/hoc/pull/958))
- Bump `alpine` from 3.22.2 to 3.23.2 ([#959](https://github.com/vbrandl/hoc/pull/959), [#966](https://github.com/vbrandl/hoc/pull/966))
- Bump `git2` from 0.20.2 to 0.20.3 ([#961](https://github.com/vbrandl/hoc/pull/961))
- Bump `reqwest` from 0.12.24 to 0.12.28 ([#961](https://github.com/vbrandl/hoc/pull/961), [#964](https://github.com/vbrandl/hoc/pull/964), [#973](https://github.com/vbrandl/hoc/pull/973))
- Bump `rust-toolchain` from 1.91.1 to 1.92.0 ([#963](https://github.com/vbrandl/hoc/pull/963))
- Bump `actions/cache` from 4 to 5 ([#962](https://github.com/vbrandl/hoc/pull/962))
- Bump `axum` from 0.8.7 to 0.8.8 ([#968](https://github.com/vbrandl/hoc/pull/968))
- Bump `gix-glob` from 0.22.1 to 0.23.0 ([#970](https://github.com/vbrandl/hoc/pull/970))
- Bump `jiff` from 0.2.16 to 0.2.17 ([#973](https://github.com/vbrandl/hoc/pull/973))
- Bump `serde_json` from 1.0.145 to 1.0.147 ([#973](https://github.com/vbrandl/hoc/pull/973))
- Bump `tempfile` from 3.23.0 to 3.24.0 ([#973](https://github.com/vbrandl/hoc/pull/973))

## [1.6.0] 2025-11-19

### Dependencies

- Bump `axum` from 0.8.6 to 0.8.7 ([#952](https://github.com/vbrandl/hoc/pull/952))
- Bump `bytes` from 1.10.1 to 1.11.0 ([#952](https://github.com/vbrandl/hoc/pull/952))
- Replace unmaintained `number-prefix` with `unit-prefix` ([#954](https://github.com/vbrandl/hoc/pull/954))

## [1.5.0] 2025-11-17

### Changes

- Layout changes ([#951](https://github.com/vbrandl/hoc/pull/951))
- Add excludes to the generator ([#951](https://github.com/vbrandl/hoc/pull/951))

### Dependencies

- Bump `tacit-css` to 1.9.4 ([#951](https://github.com/vbrandl/hoc/pull/951))

## [1.4.0] 2025-11-16

### Changes

- Better handling of default values (hide parameters with default values) ([#950](https://github.com/vbrandl/hoc/pull/950))
- Automatically detect the default branch for a repository ([#950](https://github.com/vbrandl/hoc/pull/950))

### Fixes

- fix cache clearing ([#950](https://github.com/vbrandl/hoc/pull/950))

## [1.3.0] 2025-11-16

### Changes

- Fix initial repo count, status 404 for not found pages and improved logging ([#948](https://github.com/vbrandl/hoc/pull/948))
- Fix sourcehut lookups and cache updates ([#949](https://github.com/vbrandl/hoc/pull/949))

## [1.2.0] 2025-11-16

### Changes

- Use background task to perform cloning and metrics calculation. Make the endpoints non-blocking ([#947](https://github.com/vbrandl/hoc/pull/947))

### Dependencies

- Bump `config` from 0.15.18 to 0.15.19 ([#944](https://github.com/vbrandl/hoc/pull/944))

## [1.1.0] 2025-11-14

### Changes

- use axum, update dependencies, fix bugs ([#945](https://github.com/vbrandl/hoc/pull/945))

## [1.0.0] 2025-11-06

### Changes

- implement exclude filters ([#938](https://github.com/vbrandl/hoc/pull/938))

## [0.40.0] 2025-11-01

### Changes

- dev shell using nix-flake ([#936](https://github.com/vbrandl/hoc/pull/936))
- update all dependencies ([#936](https://github.com/vbrandl/hoc/pull/936))
- use rust edtion 2024 ([#936](https://github.com/vbrandl/hoc/pull/936))
- fix docker build ([#937](https://github.com/vbrandl/hoc/pull/937))

### Dependencies
- Bump `stefanzweifel/git-auto-commit-action` from 5 to 7 ([#930](https://github.com/vbrandl/hoc/pull/930), [#934](https://github.com/vbrandl/hoc/pull/934))
- Bump `tracing-subscriber` from 0.3.19 to 0.3.20 ([#933](https://github.com/vbrandl/hoc/pull/933))
- Bump `stefanzweifel/git-auto-commit-action` from 5 to 6 ([#930](https://github.com/vbrandl/hoc/pull/930))
- Bump `actions/attest-build-provenance` from 2 to 3 ([#932](https://github.com/vbrandl/hoc/pull/932))
- Bump `actions/checkout` from 4 to 5 ([#931](https://github.com/vbrandl/hoc/pull/931))

## [0.39.0] 2025-04-09

- Document and clarify how the metric is calculated. Thank you @razum2um [#923](https://github.com/vbrandl/hoc/pull/923)

### Dependencies
- Bump `anyhow` from 1.0.89 to 1.0.97 ([#840](https://github.com/vbrandl/hoc/pull/840), [#843](https://github.com/vbrandl/hoc/pull/843), [#849](https://github.com/vbrandl/hoc/pull/849), [#850](https://github.com/vbrandl/hoc/pull/850), [#864](https://github.com/vbrandl/hoc/pull/864), [#869](https://github.com/vbrandl/hoc/pull/869), [#897](https://github.com/vbrandl/hoc/pull/897), [#904](https://github.com/vbrandl/hoc/pull/904))
- Bump `serde_json` from 1.0.128 to 1.0.140 ([#841](https://github.com/vbrandl/hoc/pull/841), [#854](https://github.com/vbrandl/hoc/pull/854), [#870](https://github.com/vbrandl/hoc/pull/870), [#877](https://github.com/vbrandl/hoc/pull/877), [#883](https://github.com/vbrandl/hoc/pull/883), [#885](https://github.com/vbrandl/hoc/pull/885), [#896](https://github.com/vbrandl/hoc/pull/896), [#903](https://github.com/vbrandl/hoc/pull/903))
- Bump `tracing-actix-web` from 0.7.13 to 0.7.16 ([#839](https://github.com/vbrandl/hoc/pull/839), [#855](https://github.com/vbrandl/hoc/pull/855), [#901](https://github.com/vbrandl/hoc/pull/901))
- Bump `bytes` from 1.7.2 to 1.10.1 ([#842](https://github.com/vbrandl/hoc/pull/842), [#861](https://github.com/vbrandl/hoc/pull/861), [#890](https://github.com/vbrandl/hoc/pull/890), [#905](https://github.com/vbrandl/hoc/pull/905))
- Bump `tokio` from 1.40.0 to 1.44.1 ([#844](https://github.com/vbrandl/hoc/pull/844), [#851](https://github.com/vbrandl/hoc/pull/851), [#863](https://github.com/vbrandl/hoc/pull/863), [#878](https://github.com/vbrandl/hoc/pull/878), [#912](https://github.com/vbrandl/hoc/pull/912), [#919](https://github.com/vbrandl/hoc/pull/919))
- Bump `serde` from 1.0.210 to 1.0.219 ([#845](https://github.com/vbrandl/hoc/pull/845), [#847](https://github.com/vbrandl/hoc/pull/847), [#853](https://github.com/vbrandl/hoc/pull/853), [#866](https://github.com/vbrandl/hoc/pull/866), [#872](https://github.com/vbrandl/hoc/pull/872), [#898](https://github.com/vbrandl/hoc/pull/898), [#910](https://github.com/vbrandl/hoc/pull/910))
- Bump `config` from 0.14.0 to 0.15.11 ([#846](https://github.com/vbrandl/hoc/pull/846), [#867](https://github.com/vbrandl/hoc/pull/867), [#868](https://github.com/vbrandl/hoc/pull/868), [#882](https://github.com/vbrandl/hoc/pull/882), [#887](https://github.com/vbrandl/hoc/pull/887), [#893](https://github.com/vbrandl/hoc/pull/893), [#906](https://github.com/vbrandl/hoc/pull/906), [#918](https://github.com/vbrandl/hoc/pull/918))
- Bump `reqwest` from 0.12.8 to 0.12.15 ([#848](https://github.com/vbrandl/hoc/pull/848), [#873](https://github.com/vbrandl/hoc/pull/873), [#874](https://github.com/vbrandl/hoc/pull/874), [#917](https://github.com/vbrandl/hoc/pull/917), [#918](https://github.com/vbrandl/hoc/pull/918), [#921](https://github.com/vbrandl/hoc/pull/921))
- Bump `tempfile` from 3.13.0 to 3.19.1 ([#852](https://github.com/vbrandl/hoc/pull/852), [#875](https://github.com/vbrandl/hoc/pull/875), [#886](https://github.com/vbrandl/hoc/pull/886), [#895](https://github.com/vbrandl/hoc/pull/895), [#919](https://github.com/vbrandl/hoc/pull/919), [#922](https://github.com/vbrandl/hoc/pull/922))
- Bump `vergen-gix` from 1.0.2 to 1.0.6 ([#858](https://github.com/vbrandl/hoc/pull/858), [#879](https://github.com/vbrandl/hoc/pull/879), [#880](https://github.com/vbrandl/hoc/pull/880))
- Bump `tracing-bunyan-formatter` from 0.3.9 to 0.3.10 ([#859](https://github.com/vbrandl/hoc/pull/859))
- Bump `tracing` from 0.1.40 to 0.1.41 ([#860](https://github.com/vbrandl/hoc/pull/860))
- Bump `tracing-subscriber` from 0.3.18 to 0.3.19 ([#862](https://github.com/vbrandl/hoc/pull/862))
- Bump `actions/attest-build-provenance` from 1 to 2 ([#865](https://github.com/vbrandl/hoc/pull/865))
- Bump `git2` from 0.19.0 to 0.20.1 ([#876](https://github.com/vbrandl/hoc/pull/876), [#920](https://github.com/vbrandl/hoc/pull/920))
- Bump `openssl-probe` from 0.1.5 to 0.1.6 ([#884](https://github.com/vbrandl/hoc/pull/884))
- Bump `ructe` from 0.17.2 to 0.18.2 ([#891](https://github.com/vbrandl/hoc/pull/891), [#892](https://github.com/vbrandl/hoc/pull/892))
- Bump `dangoslen/dependabot-changelog-helper` from 3 to 4 ([#902](https://github.com/vbrandl/hoc/pull/902))
- Bump `awc` from 3.5.1 to 3.6.0 ([#911](https://github.com/vbrandl/hoc/pull/911))
- Bump `actix-web` from 4.9.0 to 4.10.2 ([#914](https://github.com/vbrandl/hoc/pull/914))
- Bump `openssl` from 0.10.71 to 0.10.72 ([#924](https://github.com/vbrandl/hoc/pull/924))

## [0.38.0] 2024-10-16

### Fixes

- Fix redirect for non-default branches when clearing the cache ([#833](https://github.com/vbrandl/hoc/issues/833), [#834](https://github.com/vbrandl/hoc/pull/834))

## [0.37.0] 2024-10-10

### Publishing

- Publish to GitHub Packages ([#830](https://github.com/vbrandl/hoc/pull/830))

### Dependencies
- Bump `serde` from 1.0.192 to 1.0.210 ([#704](https://github.com/vbrandl/hoc/pull/704), [#719](https://github.com/vbrandl/hoc/pull/719), [#726](https://github.com/vbrandl/hoc/pull/726), [#736](https://github.com/vbrandl/hoc/pull/736), [#761](https://github.com/vbrandl/hoc/pull/761), [#766](https://github.com/vbrandl/hoc/pull/766), [#767](https://github.com/vbrandl/hoc/pull/767), [#771](https://github.com/vbrandl/hoc/pull/771), [#775](https://github.com/vbrandl/hoc/pull/775), [#787](https://github.com/vbrandl/hoc/pull/787), [#806](https://github.com/vbrandl/hoc/pull/806), [#808](https://github.com/vbrandl/hoc/pull/808), [#813](https://github.com/vbrandl/hoc/pull/813), [#819](https://github.com/vbrandl/hoc/pull/819))
- Bump `config` from 0.13.3 to 0.14.0 ([#705](https://github.com/vbrandl/hoc/pull/705), [#729](https://github.com/vbrandl/hoc/pull/729))
- Bump `openssl` from 0.10.55 to 0.10.66 ([#706](https://github.com/vbrandl/hoc/pull/706), [#797](https://github.com/vbrandl/hoc/pull/797))
- Bump `tokio` from 1.34.0 to 1.40.0 ([#707](https://github.com/vbrandl/hoc/pull/707), [#709](https://github.com/vbrandl/hoc/pull/709), [#732](https://github.com/vbrandl/hoc/pull/732), [#756](https://github.com/vbrandl/hoc/pull/756), [#776](https://github.com/vbrandl/hoc/pull/776), [#795](https://github.com/vbrandl/hoc/pull/795), [#798](https://github.com/vbrandl/hoc/pull/798), [#800](https://github.com/vbrandl/hoc/pull/800), [#810](https://github.com/vbrandl/hoc/pull/810), [#814](https://github.com/vbrandl/hoc/pull/814))
- Bump `reqwest` from 0.11.22 to 0.12.8 ([#708](https://github.com/vbrandl/hoc/pull/708), [#728](https://github.com/vbrandl/hoc/pull/728), [#741](https://github.com/vbrandl/hoc/pull/741), [#745](https://github.com/vbrandl/hoc/pull/745), [#749](https://github.com/vbrandl/hoc/pull/749), [#750](https://github.com/vbrandl/hoc/pull/750), [#754](https://github.com/vbrandl/hoc/pull/754), [#758](https://github.com/vbrandl/hoc/pull/758), [#765](https://github.com/vbrandl/hoc/pull/765), [#781](https://github.com/vbrandl/hoc/pull/781), [#811](https://github.com/vbrandl/hoc/pull/811), [#825](https://github.com/vbrandl/hoc/pull/825))
- Bump `anyhow` from 1.0.75 to 1.0.89 ([#710](https://github.com/vbrandl/hoc/pull/710), [#714](https://github.com/vbrandl/hoc/pull/714), [#720](https://github.com/vbrandl/hoc/pull/720), [#737](https://github.com/vbrandl/hoc/pull/737), [#744](https://github.com/vbrandl/hoc/pull/744), [#759](https://github.com/vbrandl/hoc/pull/759), [#768](https://github.com/vbrandl/hoc/pull/768), [#772](https://github.com/vbrandl/hoc/pull/772), [#818](https://github.com/vbrandl/hoc/pull/818), [#820](https://github.com/vbrandl/hoc/pull/820), [#821](https://github.com/vbrandl/hoc/pull/821))
- Bump `futures` from 0.3.29 to 0.3.31 ([#711](https://github.com/vbrandl/hoc/pull/711), [#826](https://github.com/vbrandl/hoc/pull/826))
- Bump `awc` from 3.2.0 to 3.5.0 ([#712](https://github.com/vbrandl/hoc/pull/712), [#731](https://github.com/vbrandl/hoc/pull/731), [#774](https://github.com/vbrandl/hoc/pull/774))
- Bump `actix-web` from 4.4.0 to 4.8.0 ([#713](https://github.com/vbrandl/hoc/pull/713), [#739](https://github.com/vbrandl/hoc/pull/739), [#773](https://github.com/vbrandl/hoc/pull/773), [#782](https://github.com/vbrandl/hoc/pull/782))
- Bump `tempfile` from 3.8.1 to 3.13.0 ([#715](https://github.com/vbrandl/hoc/pull/715), [#752](https://github.com/vbrandl/hoc/pull/752), [#804](https://github.com/vbrandl/hoc/pull/804), [#805](https://github.com/vbrandl/hoc/pull/805), [#824](https://github.com/vbrandl/hoc/pull/824))
- Bump `serde_json` from 1.0.108 to 1.0.128 ([#717](https://github.com/vbrandl/hoc/pull/717), [#722](https://github.com/vbrandl/hoc/pull/722), [#727](https://github.com/vbrandl/hoc/pull/727), [#738](https://github.com/vbrandl/hoc/pull/738), [#760](https://github.com/vbrandl/hoc/pull/760), [#770](https://github.com/vbrandl/hoc/pull/770), [#784](https://github.com/vbrandl/hoc/pull/784), [#786](https://github.com/vbrandl/hoc/pull/786), [#799](https://github.com/vbrandl/hoc/pull/799), [#802](https://github.com/vbrandl/hoc/pull/802), [#812](https://github.com/vbrandl/hoc/pull/812), [#817](https://github.com/vbrandl/hoc/pull/817))
- Bump `vergen` from 8.2.6 to 8.3.2 ([#721](https://github.com/vbrandl/hoc/pull/721), [#730](https://github.com/vbrandl/hoc/pull/730), [#793](https://github.com/vbrandl/hoc/pull/793))
- Bump `actions/cache` from 3 to 4 ([#724](https://github.com/vbrandl/hoc/pull/724))
- Bump `h2` from 0.3.20 to 0.3.26 ([#725](https://github.com/vbrandl/hoc/pull/725), [#757](https://github.com/vbrandl/hoc/pull/757))
- Bump `git2` from 0.18.1 to 0.18.3 ([#734](https://github.com/vbrandl/hoc/pull/734), [#748](https://github.com/vbrandl/hoc/pull/748))
- Bump `tracing-actix-web` from 0.7.9 to 0.7.13 ([#742](https://github.com/vbrandl/hoc/pull/742), [#777](https://github.com/vbrandl/hoc/pull/777), [#815](https://github.com/vbrandl/hoc/pull/815), [#823](https://github.com/vbrandl/hoc/pull/823))
- Bump `mio` from 0.8.9 to 0.8.11 ([#740](https://github.com/vbrandl/hoc/pull/740))
- Bump `softprops/action-gh-release` from 1 to 2 ([#743](https://github.com/vbrandl/hoc/pull/743))
- Bump `bytes` from 1.5.0 to 1.7.2 ([#751](https://github.com/vbrandl/hoc/pull/751), [#794](https://github.com/vbrandl/hoc/pull/794), [#801](https://github.com/vbrandl/hoc/pull/801), [#803](https://github.com/vbrandl/hoc/pull/803), [#822](https://github.com/vbrandl/hoc/pull/822))
- Bump `actix-rt` from 2.9.0 to 2.10.0 ([#779](https://github.com/vbrandl/hoc/pull/779))
- Bump `lazy_static` from 1.4.0 to 1.5.0 ([#783](https://github.com/vbrandl/hoc/pull/783))
- Bump `gix-path` from 0.10.8 to 0.10.10 ([#796](https://github.com/vbrandl/hoc/pull/796), [#816](https://github.com/vbrandl/hoc/pull/816))
- Bump `rustsec/audit-check` from 1 to 2 ([#827](https://github.com/vbrandl/hoc/pull/827))

## [0.36.0] 2023-11-17
### Dependencies
- Bump `serde` from 1.0.160 to 1.0.192 (#613, #617, #627, #636, #639, #640, #645, [#648](https://github.com/vbrandl/hoc/pull/648), [#650](https://github.com/vbrandl/hoc/pull/650), [#652](https://github.com/vbrandl/hoc/pull/652), [#653](https://github.com/vbrandl/hoc/pull/653), [#654](https://github.com/vbrandl/hoc/pull/654), [#655](https://github.com/vbrandl/hoc/pull/655), [#657](https://github.com/vbrandl/hoc/pull/657), [#669](https://github.com/vbrandl/hoc/pull/669), [#687](https://github.com/vbrandl/hoc/pull/687), [#692](https://github.com/vbrandl/hoc/pull/692), [#698](https://github.com/vbrandl/hoc/pull/698))
- Bump `actions/cache` from 2 to 3 (#616)
- Bump `tokio` from 1.28.0 to 1.34.0 (#618, #625, #633, #634, [#659](https://github.com/vbrandl/hoc/pull/659), [#660](https://github.com/vbrandl/hoc/pull/660), [#665](https://github.com/vbrandl/hoc/pull/665), [#686](https://github.com/vbrandl/hoc/pull/686), [#699](https://github.com/vbrandl/hoc/pull/699))
- Bump `reqwest` from 0.11.17 to 0.11.22 (#619, [#672](https://github.com/vbrandl/hoc/pull/672), [#683](https://github.com/vbrandl/hoc/pull/683), [#684](https://github.com/vbrandl/hoc/pull/684))
- Bump `vergen` from 8.1.3 to 8.2.6 (#621, #622, #635, #638, [#679](https://github.com/vbrandl/hoc/pull/679), [#697](https://github.com/vbrandl/hoc/pull/697))
- Bump `tracing-actix-web` from 0.7.4 to 0.7.9 (#623, [#656](https://github.com/vbrandl/hoc/pull/656), [#682](https://github.com/vbrandl/hoc/pull/682), [#690](https://github.com/vbrandl/hoc/pull/690), [#701](https://github.com/vbrandl/hoc/pull/701))
- Bump `git2` from 0.17.1 to 0.18.1 (#624, [#674](https://github.com/vbrandl/hoc/pull/674), [#681](https://github.com/vbrandl/hoc/pull/681))
- Bump `tempfile` from 3.5.0 to 3.8.1 (#626, [#646](https://github.com/vbrandl/hoc/pull/646), [#658](https://github.com/vbrandl/hoc/pull/658), [#667](https://github.com/vbrandl/hoc/pull/667), [#695](https://github.com/vbrandl/hoc/pull/695))
- Bump `serde_json` from 1.0.96 to 1.0.108 (#630, #632, #637, #641, #644, [#649](https://github.com/vbrandl/hoc/pull/649), [#663](https://github.com/vbrandl/hoc/pull/663), [#678](https://github.com/vbrandl/hoc/pull/678), [#680](https://github.com/vbrandl/hoc/pull/680), [#696](https://github.com/vbrandl/hoc/pull/696))
- Bump `openssl` from 0.10.50 to 0.10.55 (#631)
- Bump `tracing-bunyan-formatter` from 0.3.7 to 0.3.9 (#642, [#661](https://github.com/vbrandl/hoc/pull/661))
- Bump `anyhow` from 1.0.71 to 1.0.75 (#643, [#662](https://github.com/vbrandl/hoc/pull/662), [#664](https://github.com/vbrandl/hoc/pull/664))
- Bump `ructe` from 0.16.1 to 0.17.0 ([#647](https://github.com/vbrandl/hoc/pull/647))
- Bump `actix-rt` from 2.8.0 to 2.9.0 ([#670](https://github.com/vbrandl/hoc/pull/670))
- Bump `actix-web` from 4.3.1 to 4.4.0 ([#673](https://github.com/vbrandl/hoc/pull/673))
- Bump `awc` from 3.1.1 to 3.2.0 ([#675](https://github.com/vbrandl/hoc/pull/675))
- Bump `actions/checkout` from 3 to 4 ([#676](https://github.com/vbrandl/hoc/pull/676))
- Bump `bytes` from 1.4.0 to 1.5.0 ([#677](https://github.com/vbrandl/hoc/pull/677))
- Bump `stefanzweifel/git-auto-commit-action` from 4 to 5 ([#685](https://github.com/vbrandl/hoc/pull/685))
- Bump `tracing` from 0.1.37 to 0.1.40 ([#688](https://github.com/vbrandl/hoc/pull/688), [#689](https://github.com/vbrandl/hoc/pull/689))
- Bump `tracing-log` from 0.1.3 to 0.2.0 ([#691](https://github.com/vbrandl/hoc/pull/691), [#693](https://github.com/vbrandl/hoc/pull/693))
- Bump `futures` from 0.3.28 to 0.3.29 ([#694](https://github.com/vbrandl/hoc/pull/694))
- Bump `tracing-subscriber` from 0.3.17 to 0.3.18 ([#702](https://github.com/vbrandl/hoc/pull/702))


## [0.35.0] 2023-05-04

* Updated [`h2`](https://github.com/hyperium/h2) from 0.3.16 to 0.3.17, fixes [SEC#11] ([#599])
* Updated [`git2`](https://github.com/rust-lang/git2-rs) from 0.16.1 to 0.17.0 ([#602])
* Updated [`git2`](https://github.com/rust-lang/git2-rs) from 0.17.0 to 0.17.1 ([#603])
* Updated [`tracing-subscriber`](https://github.com/tokio-rs/tracing) from 0.3.16 to 0.3.17 ([#604])
* Updated [`tokio`](https://github.com/tokio-rs/tokio) from 1.27.0 to 1.28.0 ([#605])
* Updated [`tracing`](https://github.com/tokio-rs/tracing) from 0.1.37 to 0.1.38 ([#607])
* Updated [`vergen`](https://github.com/rustyhorde/vergen) from 8.1.1 to 8.1.3 ([#608])
* Downgrade yanked [`tracing`](https://github.com/tokio-rs/tracing) 0.1.38 to 0.1.37 ([#611])
* Updated [`reqwest`](https://github.com/seanmonstar/reqwest) from 0.11.16 to 0.11.17 ([#609])
* Updated [`anyhow`](https://github.com/dtolnay/anyhow) from 1.0.70 to 1.0.71 ([#610])

[#599]: https://github.com/vbrandl/hoc/pull/599
[#602]: https://github.com/vbrandl/hoc/pull/602
[#603]: https://github.com/vbrandl/hoc/pull/603
[#604]: https://github.com/vbrandl/hoc/pull/604
[#605]: https://github.com/vbrandl/hoc/pull/605
[#607]: https://github.com/vbrandl/hoc/pull/607
[#608]: https://github.com/vbrandl/hoc/pull/608
[#611]: https://github.com/vbrandl/hoc/pull/611
[#609]: https://github.com/vbrandl/hoc/pull/609
[#610]: https://github.com/vbrandl/hoc/pull/610

[SEC#11]: https://github.com/vbrandl/hoc/security/dependabot/11


## [0.34.0] 2023-04-13

* Updated [`tracing-actix-web`](https://github.com/LukeMathWalker/tracing-actix-web) from 0.7.2 to 0.7.3 ([#578])
* Updated [`serde`](https://github.com/serde-rs/serde) from 1.0.156 to 1.0.158 ([#580])
* Updated [`mime`](https://github.com/hyperium/mime) from 0.3.16 to 0.3.17 ([#582])
* Updated [`dotenvy`](https://github.com/allan2/dotenvy) from 0.15.6 to 0.15.7 ([#583])
* Updated [`reqwest`](https://github.com/seanmonstar/reqwest) from 0.11.14 to 0.11.16 ([#586])
* Updated [`tokio`](https://github.com/tokio-rs/tokio) from 1.26.0 to 1.27.0 ([#588])
* Updated [`tempfile`](https://github.com/Stebalien/tempfile) from 3.4.0 to 3.5.0 ([#590])
* Updated [`tracing-bunyan-formatter`](https://github.com/LukeMathWalker/tracing-bunyan-formatter) from 0.3.6 to 0.3.7 ([#593])
* Updated [`serde`](https://github.com/serde-rs/serde) from 1.0.158 to 1.0.160 ([#594])
* Updated [`serde_json`](https://github.com/serde-rs/json) from 1.0.94 to 1.0.96 ([#595])
* Updated [`openssl`](https://github.com/sfackler/rust-openssl) from 0.10.40 to 0.10.50, fixes [SEC#6], [SEC#7], and [SEC#8] ([#596])

[#578]: https://github.com/vbrandl/hoc/pull/578
[#580]: https://github.com/vbrandl/hoc/pull/580
[#582]: https://github.com/vbrandl/hoc/pull/582
[#583]: https://github.com/vbrandl/hoc/pull/583
[#586]: https://github.com/vbrandl/hoc/pull/586
[#588]: https://github.com/vbrandl/hoc/pull/588
[#590]: https://github.com/vbrandl/hoc/pull/590
[#593]: https://github.com/vbrandl/hoc/pull/593
[#594]: https://github.com/vbrandl/hoc/pull/594
[#595]: https://github.com/vbrandl/hoc/pull/595
[#596]: https://github.com/vbrandl/hoc/pull/596

[SEC#6]: https://github.com/vbrandl/hoc/security/dependabot/6
[SEC#7]: https://github.com/vbrandl/hoc/security/dependabot/7
[SEC#8]: https://github.com/vbrandl/hoc/security/dependabot/8


## [0.33.0] 2023-03-16

* Updated [`futures`](https://github.com/rust-lang/futures-rs) from 0.3.26 to 0.3.27 ([#575])
* Updated [`serde`](https://github.com/serde-rs/serde) from 1.0.152 to 1.0.156 ([#576])
* Use edition 2021 ([#577])


[#575]: https://github.com/vbrandl/hoc/pull/575
[#576]: https://github.com/vbrandl/hoc/pull/576
[#577]: https://github.com/vbrandl/hoc/pull/577


## [0.32.0] 2023-03-06

* Updated [`actix-web`](https://github.com/actix/actix-web) from 4.3.0 to 4.3.1 ([#566])
* Updated [`tempfile`](https://github.com/Stebalien/tempfile) from 3.3.0 to 3.4.0 ([#567])
* Updated [`awc`](https://github.com/actix/actix-web) from 3.1.0 to 3.1.1 ([#568])
* Updated [`tokio`](https://github.com/tokio-rs/tokio) from 1.25.0 to 1.26.0 ([#569])
* Updated [`serde_json`](https://github.com/serde-rs/json) from 1.0.93 to 1.0.94 ([#570])

[#566]: https://github.com/vbrandl/hoc/pull/566
[#567]: https://github.com/vbrandl/hoc/pull/567
[#568]: https://github.com/vbrandl/hoc/pull/568
[#569]: https://github.com/vbrandl/hoc/pull/569
[#570]: https://github.com/vbrandl/hoc/pull/570


## [0.31.0] 2023-02-13

### Dependency Updates

* Updated [`tokio`](https://github.com/tokio-rs/tokio) from 1.24.1 to 1.24.2 ([#547])
* Updated [`badgers`](https://github.com/vbrandl/badgers) from 1.1.0 to 1.2.0 ([#548])
* Updated [`reqwest`](https://github.com/seanmonstar/reqwest) from 0.11.13 to 0.11.14 ([#549])
* Updated [`bumpalo`](https://github.com/fitzgen/bumpalo) from 3.10.0 to 3.12.0 ([#550])
* Updated [`libgit2-sys`](https://github.com/rust-lang/git2-rs) from 0.14.1+1.5.0 to 0.14.2+1.5.1 ([#551])
* Updated [`git2`](https://github.com/rust-lang/git2-rs) from 0.16.0 to 0.16.1 ([#552])
* Updated [`actix-rt`](https://github.com/actix/actix-net) from 2.7.0 to 2.8.0 ([#553])
* Updated [`actix-web`](https://github.com/actix/actix-web) from 4.2.1 to 4.3.0 ([#554])
* Updated [`awc`](https://github.com/actix/actix-web) from 3.0.1 to 3.1.0 ([#555])
* Updated [`tokio`](https://github.com/tokio-rs/tokio) from 1.24.2 to 1.25.0 ([#558])
* Updated [`ructe`](https://github.com/kaj/ructe) from 0.15.0 to 0.16.1 ([#559])
* Updated [`futures`](https://github.com/rust-lang/futures-rs) from 0.3.25 to 0.3.26 ([#560])
* Updated [`bytes`](https://github.com/tokio-rs/bytes) from 1.3.0 to 1.4.0 ([#561])
* Updated [`serde_json`](https://github.com/serde-rs/json) from 1.0.91 to 1.0.92 ([#562])
* Updated [`vergen`](https://github.com/rustyhorde/vergen) from 7.5.0 to 7.5.1 ([#563])
* Updated [`serde_json`](https://github.com/serde-rs/json) from 1.0.92 to 1.0.93 ([#564])

[#547]: https://github.com/vbrandl/hoc/pull/547
[#548]: https://github.com/vbrandl/hoc/pull/548
[#550]: https://github.com/vbrandl/hoc/pull/550
[#551]: https://github.com/vbrandl/hoc/pull/551
[#552]: https://github.com/vbrandl/hoc/pull/552
[#553]: https://github.com/vbrandl/hoc/pull/553
[#554]: https://github.com/vbrandl/hoc/pull/554
[#555]: https://github.com/vbrandl/hoc/pull/555
[#558]: https://github.com/vbrandl/hoc/pull/558
[#559]: https://github.com/vbrandl/hoc/pull/559
[#560]: https://github.com/vbrandl/hoc/pull/560
[#561]: https://github.com/vbrandl/hoc/pull/561
[#562]: https://github.com/vbrandl/hoc/pull/562
[#563]: https://github.com/vbrandl/hoc/pull/563
[#564]: https://github.com/vbrandl/hoc/pull/564


## [0.30.0] 2023-01-16

### New Features

* Allow customization of the badge label ([#546])

### Dependency Updates

* Updated [`tracing-actix-web`](https://github.com/LukeMathWalker/tracing-actix-web) from 0.7.1 to 0.7.2 ([#542])
* Updated [`git2`](https://github.com/rust-lang/git2-rs) from 0.15.0 to 0.16.0 ([#544])


[#542]: https://github.com/vbrandl/hoc/pull/542
[#544]: https://github.com/vbrandl/hoc/pull/544
[#546]: https://github.com/vbrandl/hoc/pull/546

## [0.29.0] 2023-01-07

### Dependency Updates

* Updated [`badgers`](https://github.com/vbrandl/badgers) from 1.0.0 to 1.1.0 ([#530])
* Updated [`serde_json`](https://github.com/serde-rs/json) from 1.0.90 to 1.0.91 ([#531])
* Updated [`vergen`](https://github.com/rustyhorde/vergen) from 7.3.1 to 7.4.4 ([#533])
* Updated [`tracing-actix-web`](https://github.com/LukeMathWalker/tracing-actix-web) from 0.6.2 to 0.7.1 ([#534])
* Updated [`serde`](https://github.com/serde-rs/serde) from 1.0.151 to 1.0.152 ([#535])
* Updated [`tokio`](https://github.com/tokio-rs/tokio) from 1.23.0 to 1.23.1 ([#536])
* Updated [`vergen`](https://github.com/rustyhorde/vergen) from 7.4.4 to 7.5.0 ([#537])
* Updated [`tokio`](https://github.com/tokio-rs/tokio) from 1.23.1 to 1.24.1 ([#539])

[#530]: https://github.com/vbrandl/hoc/pull/530
[#531]: https://github.com/vbrandl/hoc/pull/531
[#533]: https://github.com/vbrandl/hoc/pull/533
[#534]: https://github.com/vbrandl/hoc/pull/534
[#535]: https://github.com/vbrandl/hoc/pull/535
[#536]: https://github.com/vbrandl/hoc/pull/536
[#537]: https://github.com/vbrandl/hoc/pull/537
[#539]: https://github.com/vbrandl/hoc/pull/539

## [0.28.0] 2022-12-18

### Fixes

* Fixed clippy lint `needless_borrow` ([#526])

### Dependency Updates

* Updated [`bytes`](https://github.com/tokio-rs/bytes) from 1.2.1 to 1.3.0 ([#519])
* Updated [`config`](https://github.com/mehcode/config-rs) from 0.13.2 to 0.13.3 ([#522])
* Updated [`serde_json`](https://github.com/serde-rs/json) from 1.0.88 to 1.0.90 ([#527])
* Updated [`serde`](https://github.com/serde-rs/serde) from 1.0.147 to 1.0.151 ([#528])

[#519]: https://github.com/vbrandl/hoc/pull/519
[#522]: https://github.com/vbrandl/hoc/pull/522
[#526]: https://github.com/vbrandl/hoc/pull/526
[#527]: https://github.com/vbrandl/hoc/pull/527
[#528]: https://github.com/vbrandl/hoc/pull/528

## [0.27.0] 2022-10-21

### Dependency Updates

* Updated [`futures`](https://github.com/rust-lang/futures-rs) from 0.3.24 to 0.3.25 ([#511])
* Updated [`serde_json`](https://github.com/serde-rs/json) from 1.0.86 to 1.0.87 ([#510])
* Updated [`serde`](https://github.com/serde-rs/serde) from 1.0.145 to 1.0.147 ([#512])
* Updated [`tracing-actix-web`](https://github.com/LukeMathWalker/tracing-actix-web) from 0.6.1 to 0.6.2 ([#513])
* Updated [`reqwest`](https://github.com/seanmonstar/reqwest) from 0.11.12 to 0.11.13 ([#515])
* Updated [`tokio`](https://github.com/tokio-rs/tokio) from 1.21.2 to 1.22.0 ([#516])
* Updated [`serde_json`](https://github.com/serde-rs/json) from 1.0.87 to 1.0.88 ([#517])


### Fixes

* Fix clippy lint `needless-borrow` ([#514])

[#511]: https://github.com/vbrandl/hoc/pull/511
[#510]: https://github.com/vbrandl/hoc/pull/510
[#512]: https://github.com/vbrandl/hoc/pull/512
[#513]: https://github.com/vbrandl/hoc/pull/513
[#514]: https://github.com/vbrandl/hoc/pull/514
[#515]: https://github.com/vbrandl/hoc/pull/515
[#516]: https://github.com/vbrandl/hoc/pull/516
[#517]: https://github.com/vbrandl/hoc/pull/517


## [0.26.0] 2022-10-03

### Changed

* Updated [`tracing-subscriber`](https://github.com/tokio-rs/tracing) from 0.3.15 to 0.3.16 ([#501])
* Updated [`tracing`](https://github.com/tokio-rs/tracing) from 0.1.36 to 0.1.37 ([#502])
* Updated [`serde_json`](https://github.com/serde-rs/json) from 1.0.85 to 1.0.86 ([#503])
* Updated [`tracing-bunyan-formatter`](https://github.com/LukeMathWalker/tracing-bunyan-formatter) from 0.3.3 to 0.3.4 ([#504])
* Updated [`dotenvy`](https://github.com/allan2/dotenvy) from 0.15.5 to 0.15.6 ([#508])

[#501]: https://github.com/vbrandl/hoc/pull/501
[#502]: https://github.com/vbrandl/hoc/pull/502
[#503]: https://github.com/vbrandl/hoc/pull/503
[#504]: https://github.com/vbrandl/hoc/pull/504
[#508]: https://github.com/vbrandl/hoc/pull/508
