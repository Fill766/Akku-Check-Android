# Akku-Check – alle Dateien

Lege jede Datei in GitHub an: Add file → Create new file, den Pfad (mit Schrägstrichen) ins Namensfeld tippen, Inhalt einfügen, Commit. Die Workflow-Datei zuletzt anlegen.

## 1. `.gitignore`

```
build/
.gradle/
local.properties
.idea/
*.iml
```

## 2. `settings.gradle.kts`

```
pluginManagement {
    repositories {
        google()
        mavenCentral()
        gradlePluginPortal()
    }
}
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
    }
}
rootProject.name = "AkkuCheck"
include(":app")
```

## 3. `build.gradle.kts`

```
plugins {
    id("com.android.application") version "8.5.2" apply false
    id("org.jetbrains.kotlin.android") version "1.9.24" apply false
}
```

## 4. `gradle.properties`

```
org.gradle.jvmargs=-Xmx2g -Dfile.encoding=UTF-8
android.nonTransitiveRClass=true
kotlin.code.style=official
```

## 5. `app/build.gradle.kts`

```
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
}

android {
    namespace = "de.akkucheck"
    compileSdk = 34
    defaultConfig {
        applicationId = "de.akkucheck"
        minSdk = 26
        targetSdk = 34
        versionCode = 1
        versionName = "1.0"
    }
    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
    }
    kotlinOptions { jvmTarget = "17" }
}
```

## 6. `app/src/main/AndroidManifest.xml`

```
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <uses-permission android:name="android.permission.VIBRATE" />
    <application
        android:allowBackup="false"
        android:label="Akku-Check"
        android:theme="@android:style/Theme.Material.NoActionBar">
        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:screenOrientation="portrait">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>
```

## 7. `app/src/main/java/de/akkucheck/MainActivity.kt`

```
package de.akkucheck

import android.app.Activity
import android.content.Intent
import android.content.IntentFilter
import android.content.res.ColorStateList
import android.graphics.Color
import android.graphics.Typeface
import android.graphics.drawable.GradientDrawable
import android.hardware.Sensor
import android.hardware.SensorEvent
import android.hardware.SensorEventListener
import android.hardware.SensorManager
import android.media.AudioManager
import android.media.ToneGenerator
import android.os.BatteryManager
import android.os.Bundle
import android.os.Handler
import android.os.Looper
import android.os.SystemClock
import android.os.VibrationEffect
import android.os.Vibrator
import android.view.Gravity
import android.view.MotionEvent
import android.view.View
import android.view.ViewGroup
import android.view.WindowManager
import android.widget.Button
import android.widget.CheckBox
import android.widget.LinearLayout
import android.widget.ProgressBar
import android.widget.ScrollView
import android.widget.TextView
import kotlin.math.abs
import kotlin.math.acos
import kotlin.math.max
import kotlin.math.min
import kotlin.math.roundToInt
import kotlin.math.sqrt
import kotlin.random.Random

private const val MP = ViewGroup.LayoutParams.MATCH_PARENT
private const val WC = ViewGroup.LayoutParams.WRAP_CONTENT
private val BG = 0xFF0C1118.toInt()
private val CARD = 0xFF141C27.toInt()
private val LINE = 0xFF26334A.toInt()
private val TX = 0xFFE9EEF6.toInt()
private val SUB = 0xFFC4CDDB.toInt()
private val MU = 0xFF8E9BB0.toInt()
private val AC = 0xFF5AD1FF.toInt()
private val OK = 0xFF38D27A.toInt()
private val WA = 0xFFFFBF3C.toInt()
private val BAD = 0xFFFF5252.toInt()
private val HN = mapOf(1 to "unbekannt", 2 to "gut", 3 to "überhitzt", 4 to "defekt", 5 to "Überspannung", 6 to "Fehler", 7 to "zu kalt")

class MainActivity : Activity() {
    private class Bat(val lvl: Int, val temp: Double, val volt: Int, val health: Int, val plugged: Int)

    private val h = Handler(Looper.getMainLooper())
    private var ticker: Runnable? = null
    private lateinit var content: LinearLayout
    private lateinit var scroll: ScrollView
    private lateinit var prog: ProgressBar
    private lateinit var lbl: TextView
    private lateinit var box: LinearLayout
    private lateinit var numTv: TextView
    private lateinit var msgTv: TextView
    private lateinit var cntTv: TextView
    private lateinit var pbar: ProgressBar
    private var step = 0
    private val sc = arrayOfNulls<Int>(3)
    private val tx = arrayOfNulls<String>(3)
    private var crit = false
    private var counting = false
    private var touches = 0
    private var onTouch: (() -> Unit)? = null
    private var gCnt = 0
    private var pz = 0.0
    private var first = -1L
    private var last = 0L
    private var tLo = 999.0
    private var tHi = -1.0
    @Volatile private var burn = false
    @Volatile private var sink = 0.0
    private var vib: Vibrator? = null
    private var ov: TextView? = null

    // ---------- UI-Helfer ----------
    private fun dp(v: Int) = (v * resources.displayMetrics.density).toInt()

    private fun tv(t: String, size: Float = 16f, color: Int = SUB, bold: Boolean = false) = TextView(this).apply {
        text = t; textSize = size; setTextColor(color); setPadding(0, dp(4), 0, dp(4))
        if (bold) typeface = Typeface.DEFAULT_BOLD
    }

    private fun card(vararg v: View, stroke: Int = LINE) = LinearLayout(this).apply {
        orientation = LinearLayout.VERTICAL
        setPadding(dp(18), dp(14), dp(18), dp(14))
        background = GradientDrawable().apply { setColor(CARD); cornerRadius = dp(18).toFloat(); setStroke(dp(2), stroke) }
        layoutParams = LinearLayout.LayoutParams(MP, WC).apply { bottomMargin = dp(14) }
        v.forEach { addView(it) }
    }

    private fun btn(t: String, primary: Boolean = true, on: () -> Unit) = Button(this).apply {
        text = t; isAllCaps = false; textSize = 18f; typeface = Typeface.DEFAULT_BOLD
        setTextColor(if (primary) 0xFF04131C.toInt() else TX)
        background = GradientDrawable().apply {
            cornerRadius = dp(16).toFloat()
            if (primary) setColor(AC) else { setColor(Color.TRANSPARENT); setStroke(dp(2), LINE) }
        }
        layoutParams = LinearLayout.LayoutParams(MP, dp(58)).apply { topMargin = dp(12) }
        setOnClickListener { on() }
    }

    private fun bar(p: Int, c: Int) = ProgressBar(this, null, android.R.attr.progressBarStyleHorizontal).apply {
        max = 100; progress = p
        progressTintList = ColorStateList.valueOf(c); progressBackgroundTintList = ColorStateList.valueOf(LINE)
        layoutParams = LinearLayout.LayoutParams(MP, dp(10))
    }

    private fun show(vararg v: View) {
        content.removeAllViews(); v.forEach { content.addView(it) }; scroll.scrollTo(0, 0)
    }

    private fun newBox(vararg v: View) {
        box = LinearLayout(this).apply { orientation = LinearLayout.VERTICAL; v.forEach { addView(it) } }
    }

    private fun colorOf(s: Int?) = when { s == null -> MU; s < 25 -> OK; s < 55 -> WA; else -> BAD }
    private fun word(s: Int?) = when { s == null -> "Nicht auswertbar"; s < 25 -> "Unauffällig"; s < 55 -> "Leicht auffällig"; else -> "Auffällig" }
    private fun f1(d: Double) = "%.1f".format(d)

    private fun fin(s: Int?, detail: String) {
        box.removeAllViews()
        box.addView(card(tv("Ergebnis", 19f, TX, true), tv(word(s), 17f, colorOf(s), true), tv(detail, 15f)))
        box.addView(btn("Weiter") { go(step + 1) })
        box.addView(btn("Test wiederholen", false) { go(step) })
    }

    private fun countUI(msg: String) {
        msgTv = tv(msg, 16f).apply { gravity = Gravity.CENTER }
        numTv = tv("–", 72f, TX, true).apply { gravity = Gravity.CENTER }
        pbar = bar(0, AC)
        cntTv = tv("", 15f).apply { gravity = Gravity.CENTER }
        box.removeAllViews(); box.addView(card(msgTv, numTv, pbar, cntTv))
    }

    private val tick: (Float, Int) -> Unit = { f, s -> numTv.text = "$s"; pbar.progress = (f * 100).toInt() }

    private fun timed(ms: Long, tk: (Float, Int) -> Unit, done: () -> Unit) {
        val t0 = SystemClock.elapsedRealtime()
        val r = object : Runnable {
            override fun run() {
                val e = SystemClock.elapsedRealtime() - t0
                if (e >= ms) { ticker = null; tk(1f, 0); done() }
                else { tk(e.toFloat() / ms, ((ms - e + 999) / 1000).toInt()); h.postDelayed(this, 100) }
            }
        }
        ticker = r; h.post(r)
    }

    private fun beep() {
        try { ToneGenerator(AudioManager.STREAM_MUSIC, 100).startTone(ToneGenerator.TONE_PROP_BEEP, 300) } catch (e: Exception) {}
    }

    // ---------- Ablauf ----------
    override fun onCreate(b: Bundle?) {
        super.onCreate(b)
        window.addFlags(WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON)
        window.statusBarColor = BG; window.navigationBarColor = BG
        val col = LinearLayout(this).apply { orientation = LinearLayout.VERTICAL; setPadding(dp(16), dp(12), dp(16), dp(24)) }
        val head = LinearLayout(this).apply {
            orientation = LinearLayout.HORIZONTAL
            addView(tv("Akku-Check", 22f, TX, true), LinearLayout.LayoutParams(0, WC, 1f))
        }
        lbl = tv("Start", 15f, MU); head.addView(lbl)
        prog = bar(0, AC)
        (prog.layoutParams as LinearLayout.LayoutParams).apply { topMargin = dp(6); bottomMargin = dp(14) }
        content = LinearLayout(this).apply { orientation = LinearLayout.VERTICAL }
        col.addView(head); col.addView(prog); col.addView(content)
        col.addView(tv("Ersteinschätzung – keine Diagnose. Im Zweifel immer eine Fachwerkstatt fragen.", 13f, MU).apply { gravity = Gravity.CENTER })
        scroll = ScrollView(this).apply { setBackgroundColor(BG); isFillViewport = true; addView(col) }
        setContentView(scroll)
        go(0)
    }

    override fun onDestroy() { stopAll(); super.onDestroy() }

    private fun stopAll() {
        ticker?.let { h.removeCallbacks(it) }; ticker = null
        counting = false; burn = false
        (getSystemService(SENSOR_SERVICE) as SensorManager).unregisterListener(sl)
        vib?.cancel(); vib = null
        ov?.let { (it.parent as? ViewGroup)?.removeView(it) }; ov = null
        window.attributes = window.attributes.apply { screenBrightness = WindowManager.LayoutParams.BRIGHTNESS_OVERRIDE_NONE }
    }

    private fun go(n: Int) {
        stopAll(); step = n
        prog.progress = n * 25
        lbl.text = when (n) { 0 -> "Start"; 4 -> "Auswertung"; else -> "Test $n von 3" }
        when (n) { 0 -> vStart(); 1 -> vT1(); 2 -> vT2(); 3 -> vT3(); else -> vRes() }
    }

    // ---------- Start ----------
    private fun vStart() {
        val start = btn("Check starten") { go(1) }
        start.isEnabled = false; start.alpha = 0.35f
        val cb = CheckBox(this).apply {
            text = "Ich habe die Handyhülle abgenommen und die Sicherheitshinweise gelesen."
            setTextColor(TX); textSize = 16f
            setOnCheckedChangeListener { _, c -> start.isEnabled = c; start.alpha = if (c) 1f else 0.35f }
        }
        show(
            card(tv("⚠️ Wichtiger Sicherheitshinweis", 19f, TX, true),
                tv("Diese App gibt nur eine Ersteinschätzung und ersetzt keine Prüfung durch Fachleute."),
                tv("Siehst du eine Verformung oder Wölbung, oder fühlt sich das Handy heiß an? Dann: sofort ausschalten, nicht mehr laden, nicht eindrücken und weg von brennbaren Dingen legen."), stroke = BAD),
            card(tv("So läuft der Check", 19f, TX, true), tv("1. Ghost-Touch-Test (8 Sekunden)\n2. Tisch-Wackeltest (6 Sekunden)\n3. Akku-Belastungstest (10 Sekunden)\n\nAm Ende bekommst du eine Ampel-Auswertung."), cb),
            start)
    }

    // ---------- Test 1: Ghost-Touch ----------
    override fun dispatchTouchEvent(e: MotionEvent): Boolean {
        if (counting && (e.actionMasked == MotionEvent.ACTION_DOWN || e.actionMasked == MotionEvent.ACTION_MOVE)) {
            touches++; onTouch?.invoke()
        }
        return super.dispatchTouchEvent(e)
    }

    private fun vT1() {
        newBox(btn("Test 1 starten") { t1Start() })
        show(card(tv("👆 Test 1: Ghost-Touch", 19f, TX, true),
            tv("Ein aufgeblähter Akku kann von innen gegen das Display drücken. Das Handy „tippt“ dann scheinbar von selbst."),
            tv("Nach dem Start legst du das Handy ruhig ab und berührst das Display 8 Sekunden lang nicht.")), box)
    }

    private fun t1Start() {
        countUI("Lege das Handy jetzt ab …")
        timed(3000, tick) {
            touches = 0; msgTv.text = "Nicht berühren!"; cntTv.text = "Erkannte Berührungen: 0"
            onTouch = { cntTv.text = "Erkannte Berührungen: $touches" }; counting = true
            timed(8000, tick) {
                counting = false
                val n = touches
                sc[0] = if (n == 0) 0 else if (n <= 3) 40 else 100
                tx[0] = "$n unerwartete Berührung(en)"
                fin(sc[0], if (n == 0) "Das Display blieb ruhig – keine Geisterberührungen."
                else "Das Display hat $n Berührung(en) gemeldet, obwohl niemand es angefasst hat. Das kann (muss aber nicht) an innerem Druck liegen.")
            }
        }
    }

    // ---------- Test 2: Wackeltest ----------
    private val sl = object : SensorEventListener {
        override fun onAccuracyChanged(s: Sensor?, a: Int) {}
        override fun onSensorChanged(e: SensorEvent) {
            val t = SystemClock.elapsedRealtime()
            if (e.sensor.type == Sensor.TYPE_GYROSCOPE) {
                gCnt++
                val x = Math.toDegrees(e.values[0].toDouble()); val y = Math.toDegrees(e.values[1].toDouble()); val z = Math.toDegrees(e.values[2].toDouble())
                val mag = sqrt(x * x + y * y + z * z)
                pz = max(pz, abs(z))
                if (mag > 30 && first < 0) first = t
                if (mag > 10 && first >= 0) last = t
            } else if (e.sensor.type == Sensor.TYPE_ACCELEROMETER) {
                val a = e.values
                val n = sqrt((a[0] * a[0] + a[1] * a[1] + a[2] * a[2]).toDouble())
                if (abs(n - 9.81) < 1.0) {
                    val tilt = Math.toDegrees(acos(min(1.0, abs(a[2] / n))))
                    tLo = min(tLo, tilt); tHi = max(tHi, tilt)
                }
            }
        }
    }

    private fun vT2() {
        newBox(btn("Test 2 starten") { t2Start() })
        show(card(tv("🔄 Test 2: Wackeltest", 19f, TX, true),
            tv("Ein gewölbter Akku macht die Rückseite uneben. Das Handy kippelt oder dreht sich dann wie ein Kreisel."),
            tv("1. Handy ohne Hülle mit dem Display nach unten flach auf einen Tisch legen. Der Kamerabuckel darf über die Tischkante ragen.\n2. Nach dem Signalton (nach 8 Sekunden) das Handy leicht an der Ecke anstupsen.\n3. Danach nicht mehr anfassen. Ein zweiter Ton beendet die Messung nach 6 Sekunden.")), box)
    }

    private fun t2Start() {
        val sm = getSystemService(SENSOR_SERVICE) as SensorManager
        val gyro = sm.getDefaultSensor(Sensor.TYPE_GYROSCOPE) ?: return t2Fallback("Dieses Handy hat keinen Gyrosensor.")
        countUI("Handy jetzt mit dem Display nach unten ablegen. Gleich ertönt ein Signal.")
        timed(8000, tick) {
            beep(); msgTv.text = "Jetzt leicht anstupsen und loslassen!"
            gCnt = 0; pz = 0.0; first = -1; last = 0; tLo = 999.0; tHi = -1.0
            sm.registerListener(sl, gyro, SensorManager.SENSOR_DELAY_GAME)
            sm.getDefaultSensor(Sensor.TYPE_ACCELEROMETER)?.let { sm.registerListener(sl, it, SensorManager.SENSOR_DELAY_GAME) }
            timed(6000, tick) {
                sm.unregisterListener(sl); beep()
                if (gCnt == 0) return@timed t2Fallback("Es kamen keine Sensordaten an.")
                if (first < 0) {
                    sc[1] = null; tx[1] = "Kein Anstupsen erkannt"
                    return@timed fin(null, "Es wurde kaum Bewegung gemessen. Bitte wiederhole den Test und stupse das Handy etwas kräftiger an.")
                }
                t2Result(pz, (last - first) / 1000.0, if (tHi >= tLo) tHi - tLo else 0.0, false)
            }
        }
    }

    private fun t2Result(z: Double, settle: Double, tilt: Double, sim: Boolean) {
        val s = (min(50.0, z / 150 * 50) + min(30.0, settle / 4 * 30) + min(20.0, tilt / 10 * 20)).roundToInt()
        sc[1] = s
        tx[1] = "Drehung max. ${z.roundToInt()}°/s · Auspendeln ${f1(settle)} s · Kippen ${f1(tilt)}°" + if (sim) " (Simulation)" else ""
        fin(s, "Stärkste Drehung: ${z.roundToInt()}°/s. Das Handy bewegte sich ${f1(settle)} Sekunden nach, Kippbewegung ${f1(tilt)}°. " +
            (if (s < 25) "Es lag ruhig und stabil." else "Es drehte oder kippelte deutlich – das kann auf eine gewölbte Rückseite hindeuten.") +
            if (sim) " Achtung: Das sind Demo-Werte." else "")
    }

    private fun t2Fallback(why: String) {
        box.removeAllViews()
        box.addView(card(tv("Sensor nicht verfügbar", 19f, TX, true), tv(why), stroke = WA))
        box.addView(btn("Erneut versuchen") { t2Start() })
        box.addView(btn("Simulation mit Demo-Werten", false) { t2Result(Random.nextDouble(20.0, 160.0), Random.nextDouble(0.5, 5.0), Random.nextDouble(1.0, 9.0), true) })
        box.addView(btn("Test überspringen", false) { sc[1] = null; tx[1] = "Übersprungen"; go(3) })
    }

    // ---------- Test 3: Belastungstest ----------
    private fun bat(): Bat {
        val i = registerReceiver(null, IntentFilter(Intent.ACTION_BATTERY_CHANGED))
        val l = i?.getIntExtra(BatteryManager.EXTRA_LEVEL, 0) ?: 0
        val s = i?.getIntExtra(BatteryManager.EXTRA_SCALE, 100) ?: 100
        return Bat(l * 100 / max(s, 1), (i?.getIntExtra(BatteryManager.EXTRA_TEMPERATURE, 0) ?: 0) / 10.0,
            i?.getIntExtra(BatteryManager.EXTRA_VOLTAGE, 0) ?: 0, i?.getIntExtra(BatteryManager.EXTRA_HEALTH, 1) ?: 1,
            i?.getIntExtra(BatteryManager.EXTRA_PLUGGED, 0) ?: 0)
    }

    private fun vT3() {
        newBox(btn("Test 3 starten") { t3Start() })
        show(card(tv("🔋 Test 3: Belastungstest", 19f, TX, true),
            tv("Ein beschädigter Akku verliert unter Last oft ungewöhnlich schnell Spannung. Das Handy läuft 10 Sekunden auf Volllast: weißer Bildschirm, volle Helligkeit, Vibration und starke Rechenarbeit."),
            tv("• Ladekabel vorher abziehen.\n• Das Handy kann dabei warm werden. Bei starker Hitze sofort abbrechen.")), box)
    }

    private fun t3Start() {
        val b0 = bat()
        var vMin = b0.volt; var tMax = b0.temp
        val o = TextView(this).apply {
            setBackgroundColor(Color.WHITE); setTextColor(Color.BLACK); textSize = 30f; gravity = Gravity.CENTER; text = "10"
        }
        ov = o; addContentView(o, ViewGroup.LayoutParams(MP, MP))
        window.attributes = window.attributes.apply { screenBrightness = 1f }
        @Suppress("DEPRECATION")
        val v = getSystemService(VIBRATOR_SERVICE) as Vibrator
        v.vibrate(VibrationEffect.createWaveform(longArrayOf(0, 250, 100), 0)); vib = v
        burn = true
        repeat(Runtime.getRuntime().availableProcessors()) {
            Thread { var x = 0.0; while (burn) { x += sqrt(Random.nextDouble() * 1e6) }; sink = x }.start()
        }
        timed(10000, { _, s ->
            o.text = "$s\n\nBelastungstest läuft … nicht berühren"
            val b = bat()
            if (b.volt > 0) vMin = min(vMin, b.volt)
            tMax = max(tMax, b.temp)
        }) {
            val e = bat(); stopAll()
            val ch = b0.plugged > 0 || e.plugged > 0
            val drop = b0.lvl - e.lvl
            val comp = mutableListOf<Int>(); val det = mutableListOf<String>(); val tt = mutableListOf<String>()
            if (!ch) {
                comp += when { drop <= 0 -> 0; drop == 1 -> 30; drop == 2 -> 70; else -> 100 }
                tt += "${b0.lvl}% → ${e.lvl}%"; det += "Akkustand vorher ${b0.lvl}%, nachher ${e.lvl}%."
            }
            crit = e.health in 3..6
            comp += if (crit) 100 else 0
            tt += "Zustand: ${HN[e.health] ?: "?"}"; det += "Systemzustand des Akkus: ${HN[e.health] ?: "unbekannt"}."
            if (!ch && b0.volt > 0) {
                val sag = max(0, b0.volt - vMin); val rise = max(0.0, tMax - b0.temp)
                comp += when { sag < 80 -> 0; sag < 150 -> 30; sag < 250 -> 70; else -> 100 }
                comp += when { rise < 1.5 -> 0; rise < 3 -> 30; rise < 5 -> 70; else -> 100 }
                comp += when { b0.temp > 45 -> 100; b0.temp > 40 -> 70; else -> 0 }
                tt += "Spannung −$sag mV"; tt += "Temp. ${f1(b0.temp)} °C (+${f1(rise)})"
                det += "Spannung unter Last: −$sag mV. Temperatur: ${f1(b0.temp)} °C vor dem Test, +${f1(rise)} °C währenddessen."
            }
            if (ch) det += "Das Handy war am Ladekabel, deshalb zählen Akkustand, Spannung und Temperatur nicht. Bitte Kabel abziehen und wiederholen."
            sc[2] = comp.maxOrNull(); tx[2] = tt.joinToString(" · ")
            fin(sc[2], det.joinToString(" "))
        }
    }

    // ---------- Auswertung ----------
    private fun lamp(c: Int, on: Boolean) = View(this).apply {
        background = GradientDrawable().apply { shape = GradientDrawable.OVAL; setColor(c) }
        alpha = if (on) 1f else 0.18f
        layoutParams = LinearLayout.LayoutParams(dp(56), dp(56)).apply { marginStart = dp(7); marginEnd = dp(7) }
    }

    private fun vRes() {
        val w = doubleArrayOf(0.2, 0.5, 0.3)
        val names = arrayOf("Ghost-Touch", "Wackeltest", "Belastungstest")
        var sum = 0.0; var ws = 0.0; var mx = 0
        for (i in 0..2) { val s = sc[i]; if (s != null) { sum += s * w[i]; ws += w[i]; mx = max(mx, s) } }
        val total = if (ws > 0) (sum / ws).roundToInt() else null
        var lv = when { total == null -> 3; total < 25 -> 0; total < 55 -> 1; else -> 2 }
        if (lv == 0 && mx >= 80) lv = 1
        if (crit) lv = 2
        val col = intArrayOf(OK, WA, BAD, MU)[lv]
        val title = arrayOf("Unauffällig", "Leichte Auffälligkeiten – weiter beobachten", "Hohes Risiko für aufgeblähten Akku", "Keine Auswertung möglich")[lv]
        val text = arrayOf(
            "Es gibt keine deutlichen Hinweise auf einen aufgeblähten Akku. Prüfe trotzdem ab und zu, ob die Rückseite sich wölbt oder ein Spalt im Gehäuse entsteht.",
            "Einzelne Werte waren auffällig. Schau regelmäßig nach Wölbung, Spalten und Wärme und wiederhole den Test in einigen Tagen.",
            "Mehrere Tests oder eine Systemwarnung sprechen für einen aufgeblähten oder beschädigten Akku.",
            "Es liegen keine verwertbaren Messwerte vor. Wiederhole die Tests.")[lv]
        val views = mutableListOf<View>()
        val lamps = LinearLayout(this).apply {
            gravity = Gravity.CENTER; setPadding(0, dp(4), 0, dp(10))
            addView(lamp(OK, lv == 0)); addView(lamp(WA, lv == 1)); addView(lamp(BAD, lv == 2))
        }
        val big = mutableListOf<View>(lamps, tv(title, 21f, col, true).apply { gravity = Gravity.CENTER })
        if (total != null) {
            big += tv("$total", 64f, col, true).apply { gravity = Gravity.CENTER }
            big += tv("Risiko-Score (0 = unauffällig, 100 = sehr hoch)", 13f, MU).apply { gravity = Gravity.CENTER }
        }
        big += tv(text, 15f).apply { gravity = Gravity.CENTER }
        views += card(*big.toTypedArray(), stroke = col)
        if (lv == 1 || lv == 2) views += card(tv("Das solltest du jetzt tun", 19f, TX, true),
            tv("• Nicht mehr laden – am besten ausschalten.\n• Nicht eindrücken, nicht öffnen, nicht durchstechen.\n• Von Brennbarem fernhalten, nicht im Bett oder auf dem Sofa liegen lassen.\n• So bald wie möglich eine Fachwerkstatt oder den Hersteller-Service aufsuchen.\n• Bei Rauch, Zischen oder starker Hitze: Abstand halten und Notruf 112 wählen."),
            stroke = if (lv == 2) BAD else WA)
        val rows = mutableListOf<View>(tv("Einzelwerte", 19f, TX, true))
        for (i in 0..2) {
            val s = sc[i]
            rows += tv("${names[i]} – ${if (s == null) "–" else "$s / 100"}", 16f, TX, true).apply { setPadding(0, dp(12), 0, dp(4)) }
            rows += bar(s ?: 0, colorOf(s))
            rows += tv(tx[i] ?: "Nicht durchgeführt", 13f, MU)
        }
        views += card(*rows.toTypedArray())
        views += btn("Test wiederholen") { sc.fill(null); tx.fill(null); crit = false; go(0) }
        show(*views.toTypedArray())
    }
}
```

## 8. `.github/workflows/build.yml`

```
name: Build Debug APK
on:
  push:
    branches: [main]
  workflow_dispatch:
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: 8.9
      - run: gradle assembleDebug --no-daemon
      - uses: actions/upload-artifact@v4
        with:
          name: akku-check-debug-apk
          path: app/build/outputs/apk/debug/*.apk
```

