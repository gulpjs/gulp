<p align="center">
  <a href="https://gulpjs.com">
    <img height="257" width="114" src="https://raw.githubusercontent.com/gulpjs/artwork/master/gulp-2x.png">
  </a>
  <p align="center">نظام البناء التدفّقي</p>
</p>

[![NPM version][npm-image]][npm-url] [![Downloads][downloads-image]][npm-url] [![Build Status][ci-image]][ci-url] [![Coveralls Status][coveralls-image]][coveralls-url]

## ما هو gulp؟

- **الأتمتة** - gulp هي مجموعة أدوات تساعدك على أتمتة المهام المؤلمة أو المستهلكة للوقت في سير عمل التطوير الخاص بك.
- **متعدد المنصات** - تم بناء التكاملات في جميع بيئات التطوير المتكاملة الرئيسية ويستخدم الناس gulp مع PHP و .NET و Node.js و Java ومنصات أخرى.
- **نظام بيئي قوي** - استخدم وحدات npm للقيام بأي شيء تريده + أكثر من 3000 إضافة مُنقّحة لتحويلات الملفات التدفقية.
- **بسيط** - من خلال توفير واجهة API بسيطة فقط، يسهل تعلم gulp وبسيط الاستخدام.

## التثبيت

اتبع [دليل البدء السريع][quick-start].

## خارطة الطريق

تعرف على جميع أعمالنا الجارية والقضايا المعلقة على https://github.com/orgs/gulpjs/projects.

## التوثيق

اطلع على [دليل البدء][getting-started-guide] و[مرجع API][api-docs] على موقعنا الإلكتروني!

__نعتذر عن الإزعاج! جميع التوثيقات الأخرى ستكون غير محدّثة حتى نقوم بتحديث كل شيء. يرجى فتح قضية إذا كان هناك شيء لا يعمل.__

## نموذج `gulpfile.js`

سيمنحك هذا الملف لمحة عما يفعله gulp.

```js
var gulp = require('gulp');
var less = require('gulp-less');
var babel = require('gulp-babel');
var concat = require('gulp-concat');
var uglify = require('gulp-uglify');
var rename = require('gulp-rename');
var cleanCSS = require('gulp-clean-css');
var del = require('del');

var paths = {
  styles: {
    src: 'src/styles/**/*.less',
    dest: 'assets/styles/'
  },
  scripts: {
    src: 'src/scripts/**/*.js',
    dest: 'assets/scripts/'
  }
};

/* Not all tasks need to use streams, a gulpfile is just another node program
 * and you can use all packages available on npm, but it must return either a
 * Promise, a Stream or take a callback and call it
 */
function clean() {
  // You can use multiple globbing patterns as you would with `gulp.src`,
  // for example if you are using del 2.0 or above, return its promise
  return del([ 'assets' ]);
}

/*
 * Define our tasks using plain functions
 */
function styles() {
  return gulp.src(paths.styles.src)
    .pipe(less())
    .pipe(cleanCSS())
    // pass in options to the stream
    .pipe(rename({
      basename: 'main',
      suffix: '.min'
    }))
    .pipe(gulp.dest(paths.styles.dest));
}

function scripts() {
  return gulp.src(paths.scripts.src, { sourcemaps: true })
    .pipe(babel())
    .pipe(uglify())
    .pipe(concat('main.min.js'))
    .pipe(gulp.dest(paths.scripts.dest));
}

function watch() {
  gulp.watch(paths.scripts.src, scripts);
  gulp.watch(paths.styles.src, styles);
}

/*
 * Specify if tasks run in series or parallel using `gulp.series` and `gulp.parallel`
 */
var build = gulp.series(clean, gulp.parallel(styles, scripts));

/*
 * You can use CommonJS `exports` module notation to declare tasks
 */
exports.clean = clean;
exports.styles = styles;
exports.scripts = scripts;
exports.watch = watch;
exports.build = build;
/*
 * Define default task that can be called by just running `gulp` from cli
 */
exports.default = build;
```

## استخدم أحدث إصدار من JavaScript في ملف gulpfile الخاص بك

يوفر gulp غلافًا سيتم تحميله في كود ESM الخاص بك، بحيث يمكنك تسمية ملف gulpfile الخاص بك بـ `gulpfile.mjs` أو مع تحديد `"type": "module"` في ملف `package.json` الخاص بك.

وإليك نفس المثال من أعلاه مكتوبًا بـ **ESNext**.

```js
import { src, dest, watch } from 'gulp';
import less from 'gulp-less';
import babel from 'gulp-babel';
import concat from 'gulp-concat';
import uglify from 'gulp-uglify';
import rename from 'gulp-rename';
import cleanCSS from 'gulp-clean-css';
import {deleteAsync} from 'del';

const paths = {
  styles: {
    src: 'src/styles/**/*.less',
    dest: 'assets/styles/'
  },
  scripts: {
    src: 'src/scripts/**/*.js',
    dest: 'assets/scripts/'
  }
};

/*
 * For small tasks you can export arrow functions
 */
export const clean = () => deleteAsync([ 'assets' ]);

/*
 * You can also declare named functions and export them as tasks
 */
export function styles() {
  return src(paths.styles.src)
    .pipe(less())
    .pipe(cleanCSS())
    // pass in options to the stream
    .pipe(rename({
      basename: 'main',
      suffix: '.min'
    }))
    .pipe(dest(paths.styles.dest));
}

export function scripts() {
  return src(paths.scripts.src, { sourcemaps: true })
    .pipe(babel())
    .pipe(uglify())
    .pipe(concat('main.min.js'))
    .pipe(dest(paths.scripts.dest));
}

 /*
  * You could even use `export as` to rename exported tasks
  */
function watchFiles() {
  watch(paths.scripts.src, scripts);
  watch(paths.styles.src, styles);
}
export { watchFiles as watch };

const build = gulp.series(clean, gulp.parallel(styles, scripts));
/*
 * Export a default task
 */
export default build;
```

## البناء التدريجي

يمكنك تصفية الملفات غير المتغيرة بين تشغيلات مهمة باستخدام
خيار `since` في دالة `gulp.src` و `gulp.lastRun`:
```js
const paths = {
  ...
  images: {
    src: 'src/images/**/*.{jpg,jpeg,png}',
    dest: 'build/img/'
  }
}

function images() {
  return gulp.src(paths.images.src, {since: gulp.lastRun(images)})
    .pipe(imagemin())
    .pipe(gulp.dest(paths.images.dest));
}

function watch() {
  gulp.watch(paths.images.src, images);
}
```
يتم حفظ أوقات تشغيل المهام في الذاكرة وتُفقد عند خروج gulp. سيوفر
الوقت فقط أثناء مهمة `watch` عند تشغيل مهمة `images`
للمرة الثانية.

## هل تريد المساهمة؟

يمكن لأي شخص المساعدة في جعل هذا المشروع أفضل - اطّلع على [دليل المساهمة](/CONTRIBUTING.md)!

<!-- prettier-ignore-start -->
[quick-start]: https://gulpjs.com/docs/en/getting-started/quick-start
[getting-started-guide]: https://gulpjs.com/docs/en/getting-started/quick-start
[api-docs]: https://gulpjs.com/docs/en/api/concepts
[esm-module]: https://github.com/standard-things/esm
<!-- prettier-ignore-end -->

<!-- prettier-ignore-start -->
[downloads-image]: https://img.shields.io/npm/dm/gulp.svg?style=flat-square
[npm-url]: https://www.npmjs.com/package/gulp
[npm-image]: https://img.shields.io/npm/v/gulp.svg?style=flat-square

[ci-url]: https://github.com/gulpjs/gulp/actions?query=workflow:dev
[ci-image]: https://img.shields.io/github/actions/workflow/status/gulpjs/gulp/dev.yml?branch=master&style=flat-square

[coveralls-url]: https://coveralls.io/r/gulpjs/gulp
[coveralls-image]: https://img.shields.io/coveralls/gulpjs/gulp/master.svg?style=flat-square
<!-- prettier-ignore-end -->
