
package com.psxultimate.android

import android.app.Activity
import android.os.Bundle
import android.graphics.Color
import android.view.Gravity
import android.widget.*

class MainActivity : Activity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        window.statusBarColor = Color.rgb(12, 14, 22)
        window.navigationBarColor = Color.rgb(12, 14, 22)

        val layout = LinearLayout(this)
        layout.orientation = LinearLayout.VERTICAL
        layout.setPadding(24, 35, 24, 24)
        layout.setBackgroundColor(Color.rgb(12, 14, 22))

        fun text(value: String, size: Float, color: Int) {
            val view = TextView(this)
            view.text = value
            view.textSize = size
            view.setTextColor(color)
            view.setPadding(0, 12, 0, 12)
            layout.addView(view)
        }

        fun button(value: String) {
            val btn = Button(this)
            btn.text = value
            btn.textSize = 16f
            layout.addView(btn)
        }

        text("PSX ULTIMATE", 30f, Color.WHITE)
        text("PLAYSTATION 1 EMULATOR", 12f, Color.LTGRAY)

        text("Welcome Back, Player!", 22f, Color.WHITE)

        button("▶  PLAY GAME")
        button("🎮  GAME LIBRARY")
        button("📁  LOAD BIOS")
        button("👥  MULTIPLAYER")
        button("⚙  SETTINGS")

        text("PSX Ultimate • Version 1.0", 12f, Color.GRAY)

        setContentView(layout)
    }
}
