<template>
  <div class="kalama-app" :class="{ 'dark-mode': darkMode }">
    <!-- Status Bar -->
    <div class="status-bar">
      <span class="time">{{ currentTime }}</span>
      <div class="status-icons">
        <span>{{ networkType }}</span>
        <span>🔋 {{ batteryLevel }}%</span>
        <span class="db-status" :class="{ connected: dbReady }">💾</span>
        <span class="api-status" :class="{ connected: apiReady }">🌐</span>
      </div>
    </div>

    <!-- Header -->
    <div class="header">
      <div class="header-left">
        <button class="icon-btn" @click="showMenu = true">
          <span>☰</span>
        </button>
        <h1>Kalama</h1>
      </div>
      <div class="header-right">
        <button class="icon-btn" @click="toggleDarkMode">
          <span>{{ darkMode ? '☀️' : '🌙' }}</span>
        </button>
        <button class="icon-btn" @click="clearText" v-if="currentText">
          <span>🗑️</span>
        </button>
      </div>
    </div>

    <!-- Main Writing Area -->
    <div class="main-content">
      <div class="writing-card">
        <textarea
          ref="textarea"
          v-model="currentText"
          placeholder="Start typing..."
          @input="onTextChange"
          @keydown.tab.prevent="insertTopSuggestion"
          rows="6"
        ></textarea>

        <div class="word-counter">
          <span>{{ wordCount }} words</span>
          <span>{{ currentText.length }} chars</span>
          <span class="model-badge" :class="{ ready: apiReady }">
            {{ apiReady ? '🌐 API' : '⚠️ Offline' }}
          </span>
        </div>
      </div>

      <!-- Suggestions -->
      <div class="suggestions-section" v-if="suggestions.length">
        <div class="section-header">
          <h3>Suggestions</h3>
          <button class="refresh-btn" @click="refreshSuggestions" :disabled="loading">↻</button>
        </div>
        <div class="suggestions-scroll">
          <button
            v-for="(sugg, i) in suggestions"
            :key="i"
            class="suggestion-chip"
            @click="insertWord(sugg.word)"
          >
            <span class="word">{{ sugg.word }}</span>
            <span class="prob">{{ (sugg.prob * 100).toFixed(0) }}%</span>
          </button>
        </div>
      </div>

      <!-- Analytics Section -->
      <div class="analytics-section" v-if="currentText && currentText.length > 10">
        <div class="section-header">
          <h3>Analytics</h3>
          <button class="refresh-btn" @click="analyzeText" :disabled="analyzing">↻</button>
        </div>
        <div class="analytics-cards" v-if="!analyzing && analytics">
          <div class="analytics-card">
            <div class="analytics-label">Sentiment</div>
            <div class="analytics-value" :class="analytics.sentiment.label">
              {{ analytics.sentiment.label }}
              <span class="sentiment-score"
                >{{ (analytics.sentiment.compound * 100).toFixed(0) }}%</span
              >
            </div>
            <div class="analytics-desc">{{ analytics.sentiment.interpretation }}</div>
          </div>
          <div class="analytics-card">
            <div class="analytics-label">Reading Level</div>
            <div class="analytics-value">Grade {{ analytics.readability.grade_level }}</div>
            <div class="analytics-desc">{{ analytics.readability.interpretation }}</div>
          </div>
        </div>
        <div class="analytics-loading" v-if="analyzing">
          <div class="spinner small"></div>
          <span>Analyzing...</span>
        </div>
      </div>

      <!-- Paragraph Variations -->
      <div class="variations-section" v-if="currentText && wordCount > 5">
        <div class="section-header">
          <h3>Variations</h3>
          <button class="refresh-btn" @click="generateVariations" :disabled="generatingVariations">
            ↻
          </button>
        </div>
        <div class="variations-list" v-if="!generatingVariations && variations.length">
          <div
            v-for="(variation, i) in variations"
            :key="i"
            class="variation-item"
            @click="useVariation(variation)"
          >
            <span class="variation-style">{{ variationStyles[i] }}</span>
            <p class="variation-text">{{ variation }}</p>
          </div>
        </div>
        <div class="variations-loading" v-if="generatingVariations">
          <div class="spinner small"></div>
          <span>Generating variations...</span>
        </div>
      </div>

      <!-- Loading -->
      <div class="loading-indicator" v-if="loading && !suggestions.length">
        <div class="spinner"></div>
        <span>Thinking...</span>
      </div>

      <!-- Quick Actions -->
      <div class="quick-actions" v-if="currentText">
        <button class="action-btn" @click="saveToDB">
          <span>💾</span>
          <span>Save</span>
        </button>
        <button class="action-btn" @click="copyText">
          <span>📋</span>
          <span>Copy</span>
        </button>
        <button class="action-btn" @click="shareText" v-if="isCordova">
          <span>📤</span>
          <span>Share</span>
        </button>
      </div>

      <!-- Documents List -->
      <div class="documents-section" v-if="documents.length">
        <h3>Recent Documents</h3>
        <div class="documents-list">
          <div
            v-for="doc in documents"
            :key="doc.id"
            class="document-item"
            @click="loadDocument(doc)"
          >
            <div class="doc-preview">{{ doc.content.substring(0, 50) }}...</div>
            <div class="doc-meta">
              <span>{{ new Date(doc.created_at).toLocaleDateString() }}</span>
              <button class="delete-btn" @click.stop="deleteDocument(doc.id)">🗑️</button>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Menu -->
    <transition name="slide">
      <div class="menu-overlay" v-if="showMenu" @click.self="showMenu = false">
        <div class="menu-content">
          <div class="menu-header">
            <h2>Kalama</h2>
            <button class="close-btn" @click="showMenu = false">✕</button>
          </div>

          <div class="menu-items">
            <button class="menu-item" @click="newDocument"><span>📄</span> New Document</button>
            <button class="menu-item" @click="refreshDocuments">
              <span>🔄</span> Refresh Documents
            </button>

            <div class="menu-divider"></div>

            <div class="menu-item">
              <span>🌙 Dark Mode</span>
              <label class="switch">
                <input type="checkbox" v-model="darkMode" @change="toggleDarkMode" />
                <span class="slider round"></span>
              </label>
            </div>

            <div class="menu-item">
              <span>🌐 API URL</span>
            </div>
            <input
              type="text"
              v-model="apiUrl"
              placeholder="http://localhost:8000"
              class="menu-input"
              @blur="saveApiUrl"
            />

            <div class="menu-item">
              <span>🎚️ Temperature</span>
              <span class="temp-value">{{ temperature.toFixed(1) }}</span>
            </div>
            <input
              type="range"
              v-model.number="temperature"
              min="0.3"
              max="1.2"
              step="0.1"
              class="menu-slider"
            />

            <div class="menu-item">
              <span>📊 Max Suggestions</span>
              <span class="temp-value">{{ maxSuggestions }}</span>
            </div>
            <input
              type="range"
              v-model.number="maxSuggestions"
              min="5"
              max="30"
              step="1"
              class="menu-slider"
            />

            <div class="menu-divider"></div>

            <button class="menu-item" @click="exportAll"><span>📤</span> Export All</button>
            <button class="menu-item" @click="clearAllData"><span>🗑️</span> Clear All Data</button>
            <button class="menu-item" @click="showAbout"><span>ℹ️</span> About</button>
          </div>

          <div class="menu-footer">
            <span>v1.0.0</span>
            <span>{{ apiReady ? '🌐 Online' : '⚠️ Offline' }}</span>
            <span>{{ dbReady ? '💾 SQLite' : '💾 LocalStorage' }}</span>
          </div>
        </div>
      </div>
    </transition>

    <!-- Toast -->
    <transition name="toast">
      <div class="toast" v-if="toast.show" :class="toast.type">
        {{ toast.message }}
      </div>
    </transition>
  </div>
</template>

<script>
import { ref, computed, watch, onMounted, onUnmounted } from 'vue'

export default {
  name: 'Kalama',

  setup() {
    // ========== STATE ==========
    const currentText = ref('')
    const suggestions = ref([])
    const documents = ref([])
    const loading = ref(false)
    const analyzing = ref(false)
    const generatingVariations = ref(false)
    const darkMode = ref(false)
    const showMenu = ref(false)
    const temperature = ref(0.8)
    const maxSuggestions = ref(10)
    const currentTime = ref('')
    const batteryLevel = ref(100)
    const networkType = ref('📶')
    const apiReady = ref(false)
    const dbReady = ref(false)
    const toast = ref({ show: false, message: '', type: 'info' })
    const apiUrl = ref('https://protonpixels--textrain-nextword-api.modal.run')
    const analytics = ref(null)
    const variations = ref([])
    const variationStyles = ref([])

    // Refs
    const textarea = ref(null)
    const db = ref(null)

    // Cordova detection
    const isCordova = typeof window.cordova !== 'undefined'

    // ========== COMPUTED ==========
    const wordCount = computed(() => {
      return currentText.value.trim() ? currentText.value.trim().split(/\s+/).length : 0
    })

    // ========== API FUNCTIONS ==========
    const checkApiHealth = async () => {
      try {
        const response = await fetch(`${apiUrl.value}/`)
        const data = await response.json()
        apiReady.value = true
        showToast(`Connected to ${data.name}`, 'success')
        return true
      } catch (error) {
        console.error('API not available:', error)
        apiReady.value = false
        return false
      }
    }

    const getSuggestions = async () => {
      if (!currentText.value.trim() || wordCount.value < 1) {
        suggestions.value = []
        return
      }

      loading.value = true

      try {
        if (apiReady.value) {
          const response = await fetch(`${apiUrl.value}/suggest`, {
            method: 'POST',
            headers: {
              'Content-Type': 'application/json',
            },
            body: JSON.stringify({
              text: currentText.value.trim(),
              n_suggestions: maxSuggestions.value,
              temperature: temperature.value,
            }),
          })

          if (!response.ok) throw new Error('API error')

          const data = await response.json()

          // Format suggestions for display
          suggestions.value = data.suggestions.map((word, index) => ({
            word: word,
            prob: data.probabilities[index] || 0.1,
          }))
        } else {
          // Fallback suggestions when API is down
          suggestions.value = [
            { word: 'the', prob: 0.15 },
            { word: 'and', prob: 0.12 },
            { word: 'that', prob: 0.1 },
            { word: 'for', prob: 0.08 },
            { word: 'you', prob: 0.07 },
          ].slice(0, maxSuggestions.value)
        }
      } catch (error) {
        console.error('Suggestion error:', error)
        showToast('Failed to get suggestions', 'error')
        apiReady.value = false
        // Fallback suggestions
        suggestions.value = [
          { word: 'the', prob: 0.15 },
          { word: 'and', prob: 0.12 },
          { word: 'that', prob: 0.1 },
        ]
      } finally {
        loading.value = false
      }
    }

    const analyzeText = async () => {
      if (!currentText.value.trim() || wordCount.value < 2) return

      analyzing.value = true

      try {
        if (apiReady.value) {
          const response = await fetch(`${apiUrl.value}/analyze/all`, {
            method: 'POST',
            headers: {
              'Content-Type': 'application/json',
            },
            body: JSON.stringify({
              text: currentText.value.trim(),
            }),
          })

          if (!response.ok) throw new Error('API error')

          analytics.value = await response.json()
        } else {
          // Simple client-side fallback
          analytics.value = {
            sentiment: {
              compound: 0,
              label: 'neutral',
              interpretation: 'Offline mode - limited analysis',
            },
            readability: {
              grade_level: 8,
              interpretation: 'Estimated reading level',
            },
          }
        }
      } catch (error) {
        console.error('Analysis error:', error)
        showToast('Failed to analyze text', 'error')
      } finally {
        analyzing.value = false
      }
    }

    const generateVariations = async () => {
      if (!currentText.value.trim() || wordCount.value < 5) return

      generatingVariations.value = true

      try {
        if (apiReady.value) {
          const response = await fetch(`${apiUrl.value}/generate/paragraph-variations`, {
            method: 'POST',
            headers: {
              'Content-Type': 'application/json',
            },
            body: JSON.stringify({
              paragraph: currentText.value.trim(),
              num_variations: 3,
              temperature: temperature.value,
            }),
          })

          if (!response.ok) throw new Error('API error')

          const data = await response.json()
          variations.value = data.variations
          variationStyles.value = data.styles
        } else {
          showToast('API not available for variations', 'error')
        }
      } catch (error) {
        console.error('Variation error:', error)
        showToast('Failed to generate variations', 'error')
      } finally {
        generatingVariations.value = false
      }
    }

    const getScore = async (text) => {
      try {
        if (apiReady.value) {
          const response = await fetch(`${apiUrl.value}/score`, {
            method: 'POST',
            headers: {
              'Content-Type': 'application/json',
            },
            body: JSON.stringify({
              text: text,
            }),
          })

          if (!response.ok) throw new Error('API error')

          return await response.json()
        }
      } catch (error) {
        console.error('Score error:', error)
      }
      return null
    }

    // ========== EVENT HANDLERS ==========
    const onTextChange = () => {
      if (window.textTimer) clearTimeout(window.textTimer)
      window.textTimer = setTimeout(() => {
        getSuggestions()
        if (wordCount.value > 5) {
          analyzeText()
        }
      }, 600)
    }

    const insertWord = (word) => {
      if (!textarea.value) return

      const start = textarea.value.selectionStart
      const end = textarea.value.selectionEnd
      const text = currentText.value

      const before = text.substring(0, start)
      const after = text.substring(end)
      const needsSpace = before.length > 0 && !before.endsWith(' ')

      currentText.value = before + (needsSpace ? ' ' : '') + word + ' ' + after

      if (isCordova && window.navigator.vibrate) {
        window.navigator.vibrate(10)
      }

      setTimeout(() => {
        textarea.value.focus()
        textarea.value.selectionStart = textarea.value.selectionEnd = start + word.length + 2
      }, 50)

      // Refresh suggestions after insertion
      setTimeout(getSuggestions, 100)
    }

    const insertTopSuggestion = (e) => {
      if (suggestions.value.length) {
        e.preventDefault()
        insertWord(suggestions.value[0].word)
      }
    }

    const refreshSuggestions = () => {
      if (currentText.value.trim()) {
        getSuggestions()
        showToast('Refreshed', 'success')
      }
    }

    const useVariation = (text) => {
      currentText.value = text
      showToast('Variation applied', 'success')
      variations.value = []
    }

    // ========== SQLITE DATABASE ==========
    const initDatabase = () => {
      return new Promise((resolve, reject) => {
        if (!window.sqlitePlugin) {
          console.log('SQLite plugin not available, using localStorage')
          dbReady.value = false
          resolve(null)
          return
        }

        try {
          db.value = window.sqlitePlugin.openDatabase({
            name: 'kalama.db',
            location: 'default',
            createFromLocation: 1,
            androidDatabaseProvider: 'system',
          })

          db.value.transaction((tx) => {
            tx.executeSql(
              `CREATE TABLE IF NOT EXISTS documents (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                content TEXT NOT NULL,
                created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
                updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
              )`,
              [],
              () => {
                console.log('Database initialized')
                dbReady.value = true
                resolve(db.value)
              },
              (tx, error) => {
                console.error('SQL error:', error)
                dbReady.value = false
                reject(error)
              },
            )
          })
        } catch (error) {
          console.error('Failed to open database:', error)
          dbReady.value = false
          reject(error)
        }
      })
    }

    const saveToDB = () => {
      if (!currentText.value.trim()) {
        showToast('Nothing to save', 'info')
        return
      }

      if (dbReady.value && db.value) {
        db.value.transaction((tx) => {
          tx.executeSql(
            'INSERT INTO documents (content) VALUES (?)',
            [currentText.value],
            () => {
              showToast('Saved to database', 'success')
              loadDocuments()
            },
            (tx, error) => {
              console.error('Save error:', error)
              fallbackSave()
            },
          )
        })
      } else {
        fallbackSave()
      }
    }

    const fallbackSave = () => {
      const docs = JSON.parse(localStorage.getItem('kalama_docs') || '[]')
      docs.push({
        id: Date.now(),
        content: currentText.value,
        created_at: new Date().toISOString(),
      })
      localStorage.setItem('kalama_docs', JSON.stringify(docs))
      showToast('Saved locally', 'success')
      loadDocuments()
    }

    const loadDocuments = () => {
      if (dbReady.value && db.value) {
        db.value.transaction((tx) => {
          tx.executeSql(
            'SELECT * FROM documents ORDER BY created_at DESC LIMIT 10',
            [],
            (tx, results) => {
              const docs = []
              for (let i = 0; i < results.rows.length; i++) {
                docs.push(results.rows.item(i))
              }
              documents.value = docs
            },
          )
        })
      } else {
        const docs = JSON.parse(localStorage.getItem('kalama_docs') || '[]')
        documents.value = docs.slice(0, 10)
      }
    }

    const loadDocument = (doc) => {
      currentText.value = doc.content
      showToast('Document loaded', 'success')
      showMenu.value = false

      // Trigger analysis for loaded document
      setTimeout(() => {
        getSuggestions()
        analyzeText()
      }, 100)
    }

    const deleteDocument = (id) => {
      if (dbReady.value && db.value) {
        db.value.transaction((tx) => {
          tx.executeSql('DELETE FROM documents WHERE id = ?', [id], () => {
            showToast('Document deleted', 'success')
            loadDocuments()
          })
        })
      } else {
        const docs = JSON.parse(localStorage.getItem('kalama_docs') || '[]')
        const filtered = docs.filter((d) => d.id !== id)
        localStorage.setItem('kalama_docs', JSON.stringify(filtered))
        documents.value = filtered.slice(0, 10)
        showToast('Document deleted', 'success')
      }
    }

    const refreshDocuments = () => {
      loadDocuments()
      showToast('Documents refreshed', 'success')
      showMenu.value = false
    }

    const exportAll = () => {
      if (dbReady.value && db.value) {
        db.value.transaction((tx) => {
          tx.executeSql('SELECT * FROM documents ORDER BY created_at DESC', [], (tx, results) => {
            const docs = []
            for (let i = 0; i < results.rows.length; i++) {
              docs.push(results.rows.item(i))
            }
            const json = JSON.stringify(docs, null, 2)
            downloadJSON(json, 'kalama_export.json')
          })
        })
      } else {
        const docs = JSON.parse(localStorage.getItem('kalama_docs') || '[]')
        const json = JSON.stringify(docs, null, 2)
        downloadJSON(json, 'kalama_export.json')
      }
    }

    const downloadJSON = (json, filename) => {
      const blob = new Blob([json], { type: 'application/json' })
      const url = URL.createObjectURL(blob)
      const a = document.createElement('a')
      a.href = url
      a.download = filename
      a.click()
      URL.revokeObjectURL(url)
      showToast('Exported successfully', 'success')
    }

    // ========== UTILITIES ==========
    const copyText = () => {
      navigator.clipboard.writeText(currentText.value)
      showToast('Copied!', 'success')
    }

    const shareText = () => {
      if (isCordova && window.plugins?.socialsharing) {
        window.plugins.socialsharing.share(currentText.value)
      } else {
        copyText()
      }
    }

    const clearText = () => {
      if (currentText.value && confirm('Clear all text?')) {
        currentText.value = ''
        suggestions.value = []
        analytics.value = null
        variations.value = []
        showToast('Cleared', 'success')
      }
    }

    const newDocument = () => {
      if (currentText.value && confirm('Start a new document?')) {
        currentText.value = ''
        suggestions.value = []
        analytics.value = null
        variations.value = []
        showToast('New document', 'success')
      }
      showMenu.value = false
    }

    const clearAllData = () => {
      if (confirm('Delete all saved documents?')) {
        if (dbReady.value && db.value) {
          db.value.transaction((tx) => {
            tx.executeSql('DELETE FROM documents', [], () => {
              documents.value = []
              showToast('All data cleared', 'success')
            })
          })
        } else {
          localStorage.removeItem('kalama_docs')
          documents.value = []
          showToast('All data cleared', 'success')
        }
      }
      showMenu.value = false
    }

    const saveApiUrl = () => {
      localStorage.setItem('kalama_api_url', apiUrl.value)
      checkApiHealth()
    }

    const showAbout = () => {
      alert(`Kalama v1.0.0
AI Writing Assistant
${apiReady.value ? '🌐 API Connected' : '⚠️ Offline Mode'}
${dbReady.value ? '💾 SQLite' : '💾 LocalStorage'}
API: ${apiUrl.value}
primelaunch.com`)
      showMenu.value = false
    }

    const toggleDarkMode = () => {
      darkMode.value = !darkMode.value
      document.body.classList.toggle('dark-mode', darkMode.value)
      localStorage.setItem('kalama_darkmode', darkMode.value)
    }

    const showToast = (message, type = 'info') => {
      toast.value = { show: true, message, type }
      setTimeout(() => (toast.value.show = false), 2000)
    }

    const updateTime = () => {
      const now = new Date()
      currentTime.value = now.toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' })
    }

    // ========== LIFECYCLE ==========
    onMounted(() => {
      updateTime()
      setInterval(updateTime, 1000)

      // Load settings
      const savedDark = localStorage.getItem('kalama_darkmode') === 'true'
      if (savedDark) {
        darkMode.value = true
        document.body.classList.add('dark-mode')
      }

      const savedApiUrl = localStorage.getItem('kalama_api_url')
      if (savedApiUrl) apiUrl.value = savedApiUrl

      const savedTemp = localStorage.getItem('kalama_temperature')
      if (savedTemp) temperature.value = parseFloat(savedTemp)

      const savedMax = localStorage.getItem('kalama_max_suggestions')
      if (savedMax) maxSuggestions.value = parseInt(savedMax)

      // Initialize database and check API
      if (isCordova) {
        document.addEventListener('deviceready', () => {
          initDatabase().then(() => {
            loadDocuments()
            checkApiHealth()
          })
        })
      } else {
        loadDocuments()
        checkApiHealth()
      }

      // Focus textarea
      setTimeout(() => textarea.value?.focus(), 300)
    })

    onUnmounted(() => {
      if (window.textTimer) clearTimeout(window.textTimer)
    })

    // Save settings when changed
    watch(temperature, (val) => {
      localStorage.setItem('kalama_temperature', val.toString())
    })

    watch(maxSuggestions, (val) => {
      localStorage.setItem('kalama_max_suggestions', val.toString())
    })

    return {
      currentText,
      suggestions,
      documents,
      loading,
      analyzing,
      generatingVariations,
      darkMode,
      showMenu,
      temperature,
      maxSuggestions,
      currentTime,
      batteryLevel,
      networkType,
      apiReady,
      dbReady,
      toast,
      isCordova,
      textarea,
      wordCount,
      analytics,
      variations,
      variationStyles,
      apiUrl,
      onTextChange,
      insertWord,
      insertTopSuggestion,
      refreshSuggestions,
      analyzeText,
      generateVariations,
      useVariation,
      saveToDB,
      copyText,
      shareText,
      clearText,
      toggleDarkMode,
      newDocument,
      loadDocument,
      deleteDocument,
      refreshDocuments,
      exportAll,
      clearAllData,
      showAbout,
      saveApiUrl,
    }
  },
}
</script>

<style scoped>
/* ===== RESET ===== */
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
  -webkit-tap-highlight-color: transparent;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
}

.kalama-app {
  max-width: 100%;
  min-height: 100vh;
  background: #f8fafc;
  color: #1e293b;
  transition: all 0.3s;
  padding-bottom: 20px;
}

/* ===== DARK MODE ===== */
.kalama-app.dark-mode {
  background: #0f172a;
  color: #e2e8f0 !important;
}

.dark-mode .writing-card,
.dark-mode .menu-content,
.dark-mode .analytics-card,
.dark-mode .variation-item {
  background: #1e293b;
}

.dark-mode textarea {
  background: #334155;
  border-color: #475569;
  color: #f1f5f9 !important;
}

.dark-mode .action-btn {
  background: #1e293b;
  color: #e2e8f0 !important;
}

/* ===== STATUS BAR ===== */
.status-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 8px 16px;
  background: #0891b2;
  color: white;
  font-size: 0.8rem;
  font-weight: 500;
}

.status-icons {
  display: flex;
  gap: 8px;
}

/* ===== HEADER ===== */
.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 16px;
  background: white;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
}

.dark-mode .header {
  background: #1e293b;
}

.header-left {
  display: flex;
  align-items: center;
  gap: 8px;
}

.header-left h1 {
  font-size: 1.5rem;
  font-weight: 600;
  color: #0891b2;
}

.header-right {
  display: flex;
  gap: 4px;
}

.icon-btn {
  background: none;
  border: none;
  font-size: 1.3rem;
  padding: 8px;
  width: 44px;
  height: 44px;
  border-radius: 50%;
  cursor: pointer;
  color: #64748b;
  transition: background 0.2s;
}

.icon-btn:active {
  background: #f1f5f9;
}

.dark-mode .icon-btn:active {
  background: #334155;
}

/* ===== MAIN CONTENT ===== */
.main-content {
  padding: 16px;
}

/* ===== WRITING CARD ===== */
.writing-card {
  background: white;
  border-radius: 24px;
  padding: 20px;
  margin-bottom: 20px;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.05);
}

textarea {
  width: 100%;
  min-height: 180px;
  padding: 12px;
  border: 2px solid #e2e8f0;
  border-radius: 16px;
  font-size: 1rem;
  line-height: 1.6;
  resize: vertical;
  font-family: inherit;
  transition: all 0.2s;
  margin-bottom: 12px;
}

textarea:focus {
  outline: none;
  border-color: #0891b2;
}

.word-counter {
  display: flex;
  justify-content: space-between;
  color: #94a3b8;
  font-size: 0.8rem;
}

.model-badge {
  background: #0891b2;
  color: white;
  padding: 2px 8px;
  border-radius: 20px;
  font-size: 0.7rem;
  font-weight: 600;
}

/* ===== SUGGESTIONS ===== */
.suggestions-section {
  margin-bottom: 20px;
}

.section-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
}

.section-header h3 {
  font-size: 0.9rem;
  color: #64748b;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.refresh-btn {
  background: none;
  border: none;
  font-size: 1.2rem;
  padding: 4px 8px;
  border-radius: 20px;
  cursor: pointer;
  color: #64748b;
}

.refresh-btn:disabled {
  opacity: 0.5;
}

.suggestions-scroll {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  padding: 4px 0 8px;
  -webkit-overflow-scrolling: touch;
  scrollbar-width: none;
}

.suggestions-scroll::-webkit-scrollbar {
  display: none;
}

.suggestion-chip {
  background: white;
  border: 2px solid #e2e8f0;
  border-radius: 40px;
  padding: 8px 16px;
  display: flex;
  flex-direction: column;
  align-items: center;
  min-width: 80px;
  cursor: pointer;
  animation: slideUp 0.3s ease-out forwards;
  opacity: 0;
  transform: translateY(10px);
}

@keyframes slideUp {
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.suggestion-chip:active {
  background: #0891b2;
  border-color: #0891b2;
}

.suggestion-chip:active .word,
.suggestion-chip:active .prob {
  color: white;
}

.suggestion-chip .word {
  font-weight: 600;
  color: #1e293b;
  font-size: 1rem;
}

.suggestion-chip .prob {
  font-size: 0.6rem;
  color: #0891b2;
  font-weight: 600;
}

/* ===== ANALYTICS SECTION ===== */
.analytics-section,
.variations-section {
  margin-bottom: 20px;
}

.analytics-cards {
  display: flex;
  gap: 12px;
  margin-bottom: 12px;
}

.analytics-card {
  flex: 1;
  background: white;
  border-radius: 16px;
  padding: 12px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
}

.analytics-label {
  font-size: 0.7rem;
  color: #64748b;
  text-transform: uppercase;
  margin-bottom: 4px;
}

.analytics-value {
  font-size: 1rem;
  font-weight: 600;
  margin-bottom: 4px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.analytics-value.positive {
  color: #10b981;
}

.analytics-value.neutral {
  color: #94a3b8;
}

.analytics-value.negative {
  color: #ef4444;
}

.sentiment-score {
  font-size: 0.8rem;
  background: #f1f5f9;
  padding: 2px 6px;
  border-radius: 12px;
  color: #64748b;
}

.analytics-desc {
  font-size: 0.7rem;
  color: #94a3b8;
}

.analytics-loading,
.variations-loading {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 16px;
  color: #94a3b8;
  font-size: 0.8rem;
  background: #f8fafc;
  border-radius: 16px;
}

.dark-mode .analytics-loading,
.dark-mode .variations-loading {
  background: #1e293b;
}

.spinner.small {
  width: 16px;
  height: 16px;
  border-width: 2px;
}

/* ===== VARIATIONS ===== */
.variations-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.variation-item {
  background: white;
  border-radius: 16px;
  padding: 16px;
  border: 2px solid #e2e8f0;
  cursor: pointer;
  transition: all 0.2s;
}

.variation-item:active {
  border-color: #0891b2;
}

.variation-style {
  display: inline-block;
  background: #0891b2;
  color: white;
  padding: 2px 10px;
  border-radius: 20px;
  font-size: 0.6rem;
  font-weight: 600;
  margin-bottom: 8px;
}

.variation-text {
  font-size: 0.9rem;
  line-height: 1.5;
  color: #1e293b;
}

.dark-mode .variation-text {
  color: #e2e8f0;
}

/* ===== QUICK ACTIONS ===== */
.quick-actions {
  display: flex;
  gap: 8px;
  margin-bottom: 20px;
}

.action-btn {
  flex: 1;
  background: white;
  border: none;
  padding: 12px;
  border-radius: 30px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
  font-size: 0.8rem;
  color: #64748b;
  cursor: pointer;
  transition: transform 0.2s;
}

.action-btn:active {
  transform: scale(0.95);
  background: #f8fafc;
}

.action-btn span:first-child {
  font-size: 1.3rem;
}

/* ===== LOADING ===== */
.loading-indicator {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
  padding: 20px;
  color: #94a3b8;
}

.spinner {
  width: 24px;
  height: 24px;
  border: 3px solid #e2e8f0;
  border-top: 3px solid #0891b2;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  0% {
    transform: rotate(0deg);
  }
  100% {
    transform: rotate(360deg);
  }
}

/* ===== MENU ===== */
.menu-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.5);
  z-index: 1000;
}

.menu-content {
  position: absolute;
  top: 0;
  left: 0;
  bottom: 0;
  width: 280px;
  background: white;
  box-shadow: 2px 0 20px rgba(0, 0, 0, 0.2);
  display: flex;
  flex-direction: column;
  animation: slideIn 0.3s ease;
}

@keyframes slideIn {
  from {
    transform: translateX(-100%);
  }
  to {
    transform: translateX(0);
  }
}

.menu-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 16px;
  border-bottom: 1px solid #e2e8f0;
}

.menu-header h2 {
  color: #0891b2;
  font-size: 1.3rem;
}

.close-btn {
  background: none;
  border: none;
  font-size: 1.2rem;
  padding: 8px;
  width: 40px;
  height: 40px;
  border-radius: 50%;
  cursor: pointer;
  color: #64748b;
}

.menu-items {
  flex: 1;
  padding: 16px;
  overflow-y: auto;
}

.menu-item {
  width: 100%;
  background: none;
  border: none;
  padding: 14px 16px;
  text-align: left;
  font-size: 1rem;
  border-radius: 12px;
  display: flex;
  align-items: center;
  gap: 12px;
  cursor: pointer;
  color: #1e293b;
  transition: background 0.2s;
}

.menu-item:active {
  background: #f1f5f9;
}

.dark-mode .menu-item {
  color: #e2e8f0;
}

.dark-mode .menu-item:active {
  background: #334155;
}

.menu-divider {
  height: 1px;
  background: #e2e8f0;
  margin: 16px 0;
}

.temp-value {
  margin-left: auto;
  color: #0891b2;
  font-weight: 600;
}

.menu-slider {
  width: 100%;
  margin: 8px 0 16px;
  height: 4px;
  -webkit-appearance: none;
  background: linear-gradient(90deg, #0891b2, #06b6d4);
  border-radius: 2px;
}

.menu-slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  width: 20px;
  height: 20px;
  background: white;
  border: 2px solid #0891b2;
  border-radius: 50%;
  cursor: pointer;
}

.menu-input {
  width: 100%;
  padding: 10px 12px;
  margin: 0 0 16px 0;
  border: 2px solid #e2e8f0;
  border-radius: 12px;
  font-size: 0.9rem;
  background: white;
  color: #1e293b;
}

.dark-mode .menu-input {
  background: #334155;
  border-color: #475569;
  color: #e2e8f0;
}

.menu-footer {
  padding: 20px 16px;
  border-top: 1px solid #e2e8f0;
  display: flex;
  justify-content: space-between;
  color: #94a3b8;
  font-size: 0.8rem;
}

/* ===== TOGGLE SWITCH ===== */
.switch {
  position: relative;
  display: inline-block;
  width: 52px;
  height: 28px;
  margin-left: auto;
}

.switch input {
  opacity: 0;
  width: 0;
  height: 0;
}

.slider {
  position: absolute;
  cursor: pointer;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-color: #cbd5e1;
  transition: 0.3s;
}

.slider:before {
  position: absolute;
  content: '';
  height: 22px;
  width: 22px;
  left: 3px;
  bottom: 3px;
  background-color: white;
  transition: 0.3s;
}

input:checked + .slider {
  background-color: #0891b2;
}

input:checked + .slider:before {
  transform: translateX(24px);
}

.slider.round {
  border-radius: 34px;
}

.slider.round:before {
  border-radius: 50%;
}

/* ===== TOAST ===== */
.toast {
  position: fixed;
  bottom: 30px;
  left: 16px;
  right: 16px;
  background: #1e293b;
  color: white;
  padding: 14px 20px;
  border-radius: 40px;
  text-align: center;
  font-size: 0.9rem;
  z-index: 2000;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
  animation: slideUp 0.3s ease;
}

.toast.success {
  background: #10b981;
}

.toast.error {
  background: #ef4444;
}

@keyframes slideUp {
  from {
    transform: translateY(100%);
    opacity: 0;
  }
  to {
    transform: translateY(0);
    opacity: 1;
  }
}

/* ===== TRANSITIONS ===== */
.slide-enter-active,
.slide-leave-active {
  transition: opacity 0.3s;
}

.slide-enter-from,
.slide-leave-to {
  opacity: 0;
}

.toast-enter-active,
.toast-leave-active {
  transition: all 0.3s;
}

.toast-enter-from {
  transform: translateY(100%);
  opacity: 0;
}

.toast-leave-to {
  transform: translateX(100%);
  opacity: 0;
}

/* ===== DOCUMENTS ===== */
.documents-section {
  margin-top: 24px;
}

.documents-section h3 {
  font-size: 0.9rem;
  color: #64748b;
  margin-bottom: 12px;
}

.document-item {
  background: white;
  border-radius: 16px;
  padding: 12px;
  margin-bottom: 8px;
  cursor: pointer;
  border: 2px solid #e2e8f0;
  transition: all 0.2s;
}

.document-item:active {
  border-color: #0891b2;
}

.doc-preview {
  margin-bottom: 8px;
  color: #1e293b;
}

.doc-meta {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 0.7rem;
  color: #94a3b8;
}

.delete-btn {
  background: none;
  border: none;
  font-size: 1rem;
  padding: 4px;
  cursor: pointer;
  opacity: 0.5;
}

.delete-btn:active {
  opacity: 1;
}

/* ===== STATUS INDICATORS ===== */
.db-status,
.api-status {
  display: inline-block;
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #94a3b8;
}

.db-status.connected {
  background: #10b981;
  animation: pulse 2s infinite;
}

.api-status.connected {
  background: #0891b2;
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0%,
  100% {
    opacity: 1;
  }
  50% {
    opacity: 0.5;
  }
}

.model-badge.ready {
  background: #0891b2;
}

/* ===== DARK MODE OVERRIDES ===== */
.dark-mode .document-item {
  background: #1e293b;
  border-color: #334155;
}

.dark-mode .doc-preview {
  color: #e2e8f0;
}

/* ===== RESPONSIVE ===== */
@media (max-width: 380px) {
  .suggestion-chip {
    padding: 6px 12px;
    min-width: 70px;
  }

  .suggestion-chip .word {
    font-size: 0.9rem;
  }

  .analytics-cards {
    flex-direction: column;
  }
}
</style>
