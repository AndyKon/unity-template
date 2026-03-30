# Signal Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the complete technical framework for Signal — a dark point-and-click exploration game in Unity — with a playable vertical slice (one section, all systems working).

**Architecture:** Scene-per-room with a persistent GameState singleton managing discovery flags, inventory, and save data. Interaction is hotspot-based (click to interact, context-driven). Narrative is data-driven via ScriptableObjects with flag-conditional text and voice playback. All systems are decoupled — GameState is the shared bus.

**Tech Stack:** Unity 6 LTS (6000.0.x), C#, Unity UI Toolkit or uGUI, Unity Test Framework (EditMode + PlayMode), Git LFS

---

## File Structure

```
Assets/
  Scripts/
    Core/
      GameState.cs              — Singleton. Discovery flags, inventory, section power, current scene.
      SaveSystem.cs             — Serialize/deserialize GameState to 5 slots. Auto-save on section transition.
      SaveData.cs               — Plain C# serializable class. What gets written to disk.
      GameManager.cs            — MonoBehaviour singleton. Owns GameState + SaveSystem. DontDestroyOnLoad.
      EndingEvaluator.cs        — Static evaluator. Returns Ending enum based on flag ratio + mirror chain.
      Bootstrap.cs              — RuntimeInitializeOnLoadMethod. Auto-loads Managers prefab.
    Scene/
      SceneLoader.cs            — Load scenes with fade transitions. Triggers auto-save on section change.
      TransitionOverlay.cs      — Full-screen UI overlay for fade in/out.
    Interaction/
      Hotspot.cs                — MonoBehaviour on clickable objects. Defines type, action, conditions.
      HotspotData.cs            — Serializable config for a hotspot (type, required flags, item grants, etc.)
      InteractionManager.cs     — Singleton. Raycasts clicks, delegates to hotspot, manages cursor.
      CursorManager.cs          — Swaps cursor sprites based on hover context.
      FlagToggle.cs             — Per-object component. Show/hide/swap GameObjects based on discovery flags.
    Inventory/
      InventoryManager.cs       — Tracks held items. Add/remove/check. Part of GameState.
      ItemDefinition.cs         — ScriptableObject. Name, icon, description.
    Narrative/
      NarrativeManager.cs       — Singleton. Queues and displays narrative entries. Plays voice clips.
      NarrativeEntry.cs         — ScriptableObject. Text, voice clip ref, required flags, alt text/clip.
      NarrativeUI.cs            — UI component. Types out text, shows/hides panel.
    Audio/
      AudioManager.cs           — Singleton. Ambient loops, music, SFX. Crossfade on scene change.
    UI/
      MainMenuUI.cs             — Title screen. New game, load game (slot picker), quit.
      PauseMenuUI.cs            — Pause overlay. Resume, save (slot picker), quit to menu.
      InventoryUI.cs            — Inventory bar/panel. Shows held items with icons.
      SaveSlotUI.cs             — Reusable save slot picker (used by main menu and pause menu).
  Data/
    Items/                      — ItemDefinition ScriptableObjects
    Narrative/                  — NarrativeEntry ScriptableObjects
  Scenes/
    MainMenu.unity
    Section1_Hub_Room1.unity    — Vertical slice prototype room
    Section1_Hub_Room2.unity
    Section1_Hub_Room3.unity
  Prefabs/
    Hotspot.prefab
    NarrativePanel.prefab
    InventoryBar.prefab
    TransitionOverlay.prefab
  Art/
    Backgrounds/
    UI/
      Cursors/
  Audio/
    Ambience/
    Music/
    SFX/
    Voice/
  Tests/
    EditMode/
      GameStateTests.cs
      SaveSystemTests.cs
      InventoryManagerTests.cs
      EndingEvaluatorTests.cs
    PlayMode/
      HotspotIntegrationTests.cs
      SceneTransitionTests.cs
```

---

## Task 1: Unity Project Creation and Configuration

**Files:**
- Create: Unity project at `Assets/`, `Packages/`, `ProjectSettings/`
- Modify: `ProjectSettings/ProjectSettings.asset` (resolution, pixel-perfect settings)
- Create: `Assets/Tests/EditMode/EditMode.asmdef`
- Create: `Assets/Tests/PlayMode/PlayMode.asmdef`
- Create: `Assets/Scripts/Signal.asmdef`

- [ ] **Step 1: Create Unity project**

Open Unity Hub. Click "New Project." Select "2D (URP)" template. Set project name to `Signal` and location to `/Users/andrew/Repositories/anko/`. This creates the project at `/Users/andrew/Repositories/anko/Signal/`.

Note: We are creating the game as its own repo/folder, separate from `unity-template`. The template's `.gitignore`, `.gitattributes`, and LFS config should be copied into the new project.

- [ ] **Step 2: Copy template config into the new project**

```bash
cp /Users/andrew/Repositories/anko/unity-template/.gitignore /Users/andrew/Repositories/anko/Signal/.gitignore
cp /Users/andrew/Repositories/anko/unity-template/.gitattributes /Users/andrew/Repositories/anko/Signal/.gitattributes
cd /Users/andrew/Repositories/anko/Signal
git init
git lfs install
```

- [ ] **Step 3: Configure project settings**

In Unity Editor:
1. Edit → Project Settings → Player:
   - Company Name: `AndyKon`
   - Product Name: `Signal`
   - Default Screen Width: `1280`, Height: `720`
   - Fullscreen Mode: `Windowed`
2. Edit → Project Settings → Quality:
   - Set default to a single quality level (no need for multiple)
3. Edit → Project Settings → Graphics:
   - Confirm URP is active (came with template)

- [ ] **Step 4: Install Pixel Perfect Camera package**

In Unity: Window → Package Manager → Unity Registry → search "2D Pixel Perfect" → Install.

Then on the Main Camera:
1. Add component: `Pixel Perfect Camera`
2. Set Assets Pixels Per Unit: `16`
3. Set Reference Resolution: `320x180`
4. Enable "Upscale Render Texture"

- [ ] **Step 5: Create assembly definitions for scripts and tests**

Create `Assets/Scripts/Signal.asmdef`:
```json
{
    "name": "Signal",
    "rootNamespace": "Signal",
    "references": [],
    "includePlatforms": [],
    "excludePlatforms": [],
    "allowUnsafeCode": false,
    "overrideReferences": false,
    "precompiledReferences": [],
    "autoReferenced": true,
    "defineConstraints": [],
    "versionDefines": [],
    "noEngineReferences": false
}
```

Create `Assets/Tests/EditMode/EditMode.asmdef`:
```json
{
    "name": "EditModeTests",
    "rootNamespace": "Signal.Tests.EditMode",
    "references": ["Signal"],
    "includePlatforms": ["Editor"],
    "excludePlatforms": [],
    "allowUnsafeCode": false,
    "overrideReferences": true,
    "precompiledReferences": ["nunit.framework.dll"],
    "autoReferenced": false,
    "defineConstraints": ["UNITY_INCLUDE_TESTS"],
    "versionDefines": [],
    "noEngineReferences": false
}
```

Create `Assets/Tests/PlayMode/PlayMode.asmdef`:
```json
{
    "name": "PlayModeTests",
    "rootNamespace": "Signal.Tests.PlayMode",
    "references": ["Signal", "UnityEngine.TestRunner", "UnityEditor.TestRunner"],
    "includePlatforms": [],
    "excludePlatforms": [],
    "allowUnsafeCode": false,
    "overrideReferences": true,
    "precompiledReferences": ["nunit.framework.dll"],
    "autoReferenced": false,
    "defineConstraints": ["UNITY_INCLUDE_TESTS"],
    "versionDefines": [],
    "noEngineReferences": false
}
```

- [ ] **Step 6: Create folder structure**

In the Unity Editor Project window, create these folders:
```
Assets/Scripts/Core/
Assets/Scripts/Scene/
Assets/Scripts/Interaction/
Assets/Scripts/Inventory/
Assets/Scripts/Narrative/
Assets/Scripts/Audio/
Assets/Scripts/UI/
Assets/Data/Items/
Assets/Data/Narrative/
Assets/Scenes/
Assets/Prefabs/
Assets/Art/Backgrounds/
Assets/Art/UI/Cursors/
Assets/Audio/Ambience/
Assets/Audio/Music/
Assets/Audio/SFX/
Assets/Audio/Voice/
```

- [ ] **Step 7: Commit**

```bash
cd /Users/andrew/Repositories/anko/Signal
git add .gitignore .gitattributes Assets/ Packages/ ProjectSettings/
git commit -m "feat: initial Unity project setup with 2D URP, pixel perfect camera, test framework"
```

---

## Task 2: GameState Core

**Files:**
- Create: `Assets/Scripts/Core/GameState.cs`
- Create: `Assets/Scripts/Core/SaveData.cs`
- Test: `Assets/Tests/EditMode/GameStateTests.cs`

- [ ] **Step 1: Write failing tests for GameState**

Create `Assets/Tests/EditMode/GameStateTests.cs`:

```csharp
using NUnit.Framework;
using Signal.Core;

namespace Signal.Tests.EditMode
{
    public class GameStateTests
    {
        private GameState _state;

        [SetUp]
        public void SetUp()
        {
            _state = new GameState();
        }

        [Test]
        public void NewState_HasNoFlags()
        {
            Assert.AreEqual(0, _state.FlagCount);
        }

        [Test]
        public void SetFlag_FlagIsPresent()
        {
            _state.SetFlag("found_crew_log_01");
            Assert.IsTrue(_state.HasFlag("found_crew_log_01"));
        }

        [Test]
        public void HasFlag_ReturnsFalseForUnsetFlag()
        {
            Assert.IsFalse(_state.HasFlag("nonexistent"));
        }

        [Test]
        public void FlagCount_ReturnsCorrectCount()
        {
            _state.SetFlag("flag_a");
            _state.SetFlag("flag_b");
            _state.SetFlag("flag_c");
            Assert.AreEqual(3, _state.FlagCount);
        }

        [Test]
        public void SetFlag_Duplicate_DoesNotIncrementCount()
        {
            _state.SetFlag("flag_a");
            _state.SetFlag("flag_a");
            Assert.AreEqual(1, _state.FlagCount);
        }

        [Test]
        public void FlagRatio_ReturnsCorrectPercentage()
        {
            _state.RegisterTotalOptionalFlags(10);
            _state.SetFlag("a");
            _state.SetFlag("b");
            _state.SetFlag("c");
            Assert.AreEqual(0.3f, _state.FlagRatio, 0.001f);
        }

        [Test]
        public void SetSectionPowered_SectionIsPowered()
        {
            _state.SetSectionPowered(1);
            Assert.IsTrue(_state.IsSectionPowered(1));
            Assert.IsFalse(_state.IsSectionPowered(2));
        }

        [Test]
        public void CurrentScene_DefaultsToEmpty()
        {
            Assert.AreEqual("", _state.CurrentScene);
        }

        [Test]
        public void SetCurrentScene_UpdatesValue()
        {
            _state.CurrentScene = "Section1_Hub_Room1";
            Assert.AreEqual("Section1_Hub_Room1", _state.CurrentScene);
        }

        [Test]
        public void ToSaveData_RoundTrips()
        {
            _state.SetFlag("flag_a");
            _state.SetFlag("flag_b");
            _state.SetSectionPowered(1);
            _state.CurrentScene = "Section1_Hub_Room2";
            _state.RegisterTotalOptionalFlags(20);

            SaveData data = _state.ToSaveData();
            var restored = new GameState();
            restored.LoadFromSaveData(data);

            Assert.IsTrue(restored.HasFlag("flag_a"));
            Assert.IsTrue(restored.HasFlag("flag_b"));
            Assert.IsFalse(restored.HasFlag("flag_c"));
            Assert.IsTrue(restored.IsSectionPowered(1));
            Assert.IsFalse(restored.IsSectionPowered(2));
            Assert.AreEqual("Section1_Hub_Room2", restored.CurrentScene);
            Assert.AreEqual(2, restored.FlagCount);
        }

        [Test]
        public void Reset_ClearsAllState()
        {
            _state.SetFlag("flag_a");
            _state.SetSectionPowered(1);
            _state.CurrentScene = "somewhere";
            _state.Reset();

            Assert.AreEqual(0, _state.FlagCount);
            Assert.IsFalse(_state.IsSectionPowered(1));
            Assert.AreEqual("", _state.CurrentScene);
        }
    }
}
```

- [ ] **Step 2: Run tests — verify they fail**

In Unity: Window → General → Test Runner → EditMode tab → Run All.
Expected: All tests fail (classes don't exist yet).

- [ ] **Step 3: Implement SaveData**

Create `Assets/Scripts/Core/SaveData.cs`:

```csharp
using System;
using System.Collections.Generic;

namespace Signal.Core
{
    [Serializable]
    public class SaveData
    {
        public List<string> Flags = new();
        public List<int> PoweredSections = new();
        public string CurrentScene = "";
        public List<string> InventoryItems = new();
        public int TotalOptionalFlags;
    }
}
```

- [ ] **Step 4: Implement GameState**

Create `Assets/Scripts/Core/GameState.cs`:

```csharp
using System.Collections.Generic;

namespace Signal.Core
{
    public class GameState
    {
        private readonly HashSet<string> _flags = new();
        private readonly HashSet<int> _poweredSections = new();
        private readonly List<string> _inventory = new();
        private int _totalOptionalFlags;

        public string CurrentScene { get; set; } = "";
        public int FlagCount => _flags.Count;
        public float FlagRatio => _totalOptionalFlags > 0 ? (float)_flags.Count / _totalOptionalFlags : 0f;
        public IReadOnlyList<string> Inventory => _inventory;

        public void SetFlag(string flag) => _flags.Add(flag);
        public bool HasFlag(string flag) => _flags.Contains(flag);
        public void RegisterTotalOptionalFlags(int total) => _totalOptionalFlags = total;

        public void SetSectionPowered(int section) => _poweredSections.Add(section);
        public bool IsSectionPowered(int section) => _poweredSections.Contains(section);

        public void AddItem(string itemId)
        {
            if (!_inventory.Contains(itemId))
                _inventory.Add(itemId);
        }

        public void RemoveItem(string itemId) => _inventory.Remove(itemId);
        public bool HasItem(string itemId) => _inventory.Contains(itemId);

        public SaveData ToSaveData()
        {
            return new SaveData
            {
                Flags = new List<string>(_flags),
                PoweredSections = new List<int>(_poweredSections),
                CurrentScene = CurrentScene,
                InventoryItems = new List<string>(_inventory),
                TotalOptionalFlags = _totalOptionalFlags
            };
        }

        public void LoadFromSaveData(SaveData data)
        {
            Reset();
            foreach (var flag in data.Flags) _flags.Add(flag);
            foreach (var section in data.PoweredSections) _poweredSections.Add(section);
            CurrentScene = data.CurrentScene;
            foreach (var item in data.InventoryItems) _inventory.Add(item);
            _totalOptionalFlags = data.TotalOptionalFlags;
        }

        public void Reset()
        {
            _flags.Clear();
            _poweredSections.Clear();
            _inventory.Clear();
            CurrentScene = "";
            _totalOptionalFlags = 0;
        }
    }
}
```

- [ ] **Step 5: Run tests — verify they pass**

Unity Test Runner → EditMode → Run All.
Expected: All 11 tests pass.

- [ ] **Step 6: Commit**

```bash
git add Assets/Scripts/Core/GameState.cs Assets/Scripts/Core/SaveData.cs Assets/Tests/EditMode/GameStateTests.cs
git commit -m "feat: GameState with discovery flags, section power, inventory, and serialization"
```

---

## Task 3: Save System

**Files:**
- Create: `Assets/Scripts/Core/SaveSystem.cs`
- Test: `Assets/Tests/EditMode/SaveSystemTests.cs`

- [ ] **Step 1: Write failing tests for SaveSystem**

Create `Assets/Tests/EditMode/SaveSystemTests.cs`:

```csharp
using System.IO;
using NUnit.Framework;
using Signal.Core;

namespace Signal.Tests.EditMode
{
    public class SaveSystemTests
    {
        private string _testSaveDir;

        [SetUp]
        public void SetUp()
        {
            _testSaveDir = Path.Combine(Path.GetTempPath(), "SignalTestSaves");
            if (Directory.Exists(_testSaveDir))
                Directory.Delete(_testSaveDir, true);
        }

        [TearDown]
        public void TearDown()
        {
            if (Directory.Exists(_testSaveDir))
                Directory.Delete(_testSaveDir, true);
        }

        [Test]
        public void Save_CreatesFile()
        {
            var system = new SaveSystem(_testSaveDir, 5);
            var data = new SaveData { CurrentScene = "test_scene" };
            system.Save(0, data);

            Assert.IsTrue(system.SlotExists(0));
        }

        [Test]
        public void Load_RestoresSavedData()
        {
            var system = new SaveSystem(_testSaveDir, 5);
            var data = new SaveData
            {
                CurrentScene = "Section1_Hub_Room2",
                Flags = new() { "flag_a", "flag_b" },
                PoweredSections = new() { 1 },
                InventoryItems = new() { "keycard_a" }
            };
            system.Save(0, data);
            SaveData loaded = system.Load(0);

            Assert.AreEqual("Section1_Hub_Room2", loaded.CurrentScene);
            Assert.Contains("flag_a", loaded.Flags);
            Assert.Contains("flag_b", loaded.Flags);
            Assert.Contains(1, loaded.PoweredSections);
            Assert.Contains("keycard_a", loaded.InventoryItems);
        }

        [Test]
        public void SlotExists_FalseForEmptySlot()
        {
            var system = new SaveSystem(_testSaveDir, 5);
            Assert.IsFalse(system.SlotExists(0));
        }

        [Test]
        public void Save_InvalidSlot_ReturnsFalse()
        {
            var system = new SaveSystem(_testSaveDir, 5);
            var data = new SaveData();
            Assert.IsFalse(system.Save(5, data));
            Assert.IsFalse(system.Save(-1, data));
        }

        [Test]
        public void Load_EmptySlot_ReturnsNull()
        {
            var system = new SaveSystem(_testSaveDir, 5);
            Assert.IsNull(system.Load(0));
        }

        [Test]
        public void Delete_RemovesSlot()
        {
            var system = new SaveSystem(_testSaveDir, 5);
            system.Save(0, new SaveData { CurrentScene = "test" });
            Assert.IsTrue(system.SlotExists(0));

            system.Delete(0);
            Assert.IsFalse(system.SlotExists(0));
        }

        [Test]
        public void MultipleSlotsWorkIndependently()
        {
            var system = new SaveSystem(_testSaveDir, 5);
            system.Save(0, new SaveData { CurrentScene = "scene_a" });
            system.Save(2, new SaveData { CurrentScene = "scene_b" });

            Assert.AreEqual("scene_a", system.Load(0).CurrentScene);
            Assert.AreEqual("scene_b", system.Load(2).CurrentScene);
            Assert.IsFalse(system.SlotExists(1));
        }
    }
}
```

- [ ] **Step 2: Run tests — verify they fail**

Unity Test Runner → EditMode → Run All.
Expected: Compilation error — `SaveSystem` doesn't exist.

- [ ] **Step 3: Implement SaveSystem**

Create `Assets/Scripts/Core/SaveSystem.cs`:

```csharp
using System;
using System.IO;
using UnityEngine;

namespace Signal.Core
{
    public class SaveSystem
    {
        private readonly string _saveDirectory;
        private readonly int _maxSlots;

        public SaveSystem(string saveDirectory, int maxSlots)
        {
            _saveDirectory = saveDirectory;
            _maxSlots = maxSlots;
        }

        public bool Save(int slot, SaveData data)
        {
            if (slot < 0 || slot >= _maxSlots) return false;

            Directory.CreateDirectory(_saveDirectory);
            string path = GetSlotPath(slot);
            string json = JsonUtility.ToJson(data, true);
            File.WriteAllText(path, json);
            return true;
        }

        public SaveData Load(int slot)
        {
            if (slot < 0 || slot >= _maxSlots) return null;

            string path = GetSlotPath(slot);
            if (!File.Exists(path)) return null;

            string json = File.ReadAllText(path);
            return JsonUtility.FromJson<SaveData>(json);
        }

        public bool SlotExists(int slot)
        {
            if (slot < 0 || slot >= _maxSlots) return false;
            return File.Exists(GetSlotPath(slot));
        }

        public void Delete(int slot)
        {
            string path = GetSlotPath(slot);
            if (File.Exists(path))
                File.Delete(path);
        }

        private string GetSlotPath(int slot) =>
            Path.Combine(_saveDirectory, $"save_{slot}.json");
    }
}
```

- [ ] **Step 4: Run tests — verify they pass**

Unity Test Runner → EditMode → Run All.
Expected: All SaveSystem tests pass (7 tests).

- [ ] **Step 5: Commit**

```bash
git add Assets/Scripts/Core/SaveSystem.cs Assets/Tests/EditMode/SaveSystemTests.cs
git commit -m "feat: SaveSystem with 5 slots, JSON serialization, delete support"
```

---

## Task 4: GameManager Singleton (MonoBehaviour Bridge)

**Files:**
- Create: `Assets/Scripts/Core/GameManager.cs`

This is the MonoBehaviour singleton that owns the `GameState` and `SaveSystem` instances and persists across scenes via `DontDestroyOnLoad`.

- [ ] **Step 1: Implement GameManager**

Create `Assets/Scripts/Core/GameManager.cs`:

```csharp
using UnityEngine;

namespace Signal.Core
{
    public class GameManager : MonoBehaviour
    {
        public static GameManager Instance { get; private set; }

        public GameState State { get; private set; }
        public SaveSystem SaveSystem { get; private set; }

        private const int MaxSaveSlots = 5;

        private void Awake()
        {
            if (Instance != null && Instance != this)
            {
                Destroy(gameObject);
                return;
            }

            Instance = this;
            DontDestroyOnLoad(gameObject);

            State = new GameState();
            string saveDir = System.IO.Path.Combine(Application.persistentDataPath, "saves");
            SaveSystem = new SaveSystem(saveDir, MaxSaveSlots);
        }

        public void SaveToSlot(int slot)
        {
            SaveData data = State.ToSaveData();
            SaveSystem.Save(slot, data);
        }

        public bool LoadFromSlot(int slot)
        {
            SaveData data = SaveSystem.Load(slot);
            if (data == null) return false;
            State.LoadFromSaveData(data);
            return true;
        }

        public void NewGame()
        {
            State.Reset();
        }
    }
}
```

- [ ] **Step 2: Verify it compiles**

Switch to Unity Editor, wait for compilation. No errors in console.

- [ ] **Step 3: Commit**

```bash
git add Assets/Scripts/Core/GameManager.cs
git commit -m "feat: GameManager singleton bridging GameState and SaveSystem to MonoBehaviour lifecycle"
```

---

## Task 5: Scene Loader with Fade Transitions

**Files:**
- Create: `Assets/Scripts/Scene/SceneLoader.cs`
- Create: `Assets/Scripts/Scene/TransitionOverlay.cs`

- [ ] **Step 1: Implement TransitionOverlay**

Create `Assets/Scripts/Scene/TransitionOverlay.cs`:

```csharp
using System.Collections;
using UnityEngine;
using UnityEngine.UI;

namespace Signal.Scene
{
    public class TransitionOverlay : MonoBehaviour
    {
        [SerializeField] private Image _overlay;
        [SerializeField] private float _fadeDuration = 0.5f;

        public float FadeDuration => _fadeDuration;

        public IEnumerator FadeOut()
        {
            yield return Fade(0f, 1f);
        }

        public IEnumerator FadeIn()
        {
            yield return Fade(1f, 0f);
        }

        private IEnumerator Fade(float from, float to)
        {
            float elapsed = 0f;
            Color color = _overlay.color;

            while (elapsed < _fadeDuration)
            {
                elapsed += Time.deltaTime;
                color.a = Mathf.Lerp(from, to, elapsed / _fadeDuration);
                _overlay.color = color;
                yield return null;
            }

            color.a = to;
            _overlay.color = color;
        }
    }
}
```

- [ ] **Step 2: Implement SceneLoader**

Create `Assets/Scripts/Scene/SceneLoader.cs`:

```csharp
using System.Collections;
using UnityEngine;
using UnityEngine.SceneManagement;
using Signal.Core;

namespace Signal.Scene
{
    public class SceneLoader : MonoBehaviour
    {
        public static SceneLoader Instance { get; private set; }

        [SerializeField] private TransitionOverlay _overlay;

        private bool _isLoading;

        private void Awake()
        {
            if (Instance != null && Instance != this)
            {
                Destroy(gameObject);
                return;
            }

            Instance = this;
            DontDestroyOnLoad(gameObject);
        }

        public void LoadScene(string sceneName, bool isNewSection = false)
        {
            if (_isLoading) return;
            StartCoroutine(LoadSceneRoutine(sceneName, isNewSection));
        }

        private IEnumerator LoadSceneRoutine(string sceneName, bool isNewSection)
        {
            _isLoading = true;

            yield return _overlay.FadeOut();

            AsyncOperation load = SceneManager.LoadSceneAsync(sceneName);
            while (!load.isDone)
                yield return null;

            if (GameManager.Instance != null)
            {
                GameManager.Instance.State.CurrentScene = sceneName;

                if (isNewSection)
                    GameManager.Instance.SaveToSlot(GetAutoSaveSlot());
            }

            yield return _overlay.FadeIn();

            _isLoading = false;
        }

        // Slot 0 is reserved for auto-save. Slots 1-4 are manual saves.
        private int GetAutoSaveSlot() => 0;
    }
}
```

- [ ] **Step 3: Create TransitionOverlay prefab**

In Unity Editor:
1. Create a new Canvas (GameObject → UI → Canvas). Name it `TransitionCanvas`.
2. Set Canvas Sort Order to `999` (renders above everything).
3. Add child: UI → Image. Name it `Overlay`. Set color to black (0,0,0,0 — transparent initially). Stretch to fill canvas (anchor min 0,0 max 1,1, offsets all 0).
4. Add `TransitionOverlay` component to the Canvas. Drag the `Overlay` Image into the `_overlay` field.
5. Add `SceneLoader` component to the Canvas. Drag the `TransitionOverlay` into the `_overlay` field.
6. Drag the Canvas into `Assets/Prefabs/` to create `TransitionOverlay.prefab`.

- [ ] **Step 4: Verify compilation**

Unity Editor — no console errors.

- [ ] **Step 5: Commit**

```bash
git add Assets/Scripts/Scene/ Assets/Prefabs/TransitionOverlay.prefab
git commit -m "feat: SceneLoader with fade transitions and auto-save on section change"
```

---

## Task 6: Hotspot Interaction System

**Files:**
- Create: `Assets/Scripts/Interaction/HotspotData.cs`
- Create: `Assets/Scripts/Interaction/Hotspot.cs`
- Create: `Assets/Scripts/Interaction/InteractionManager.cs`
- Create: `Assets/Scripts/Interaction/CursorManager.cs`

- [ ] **Step 1: Implement HotspotData**

Create `Assets/Scripts/Interaction/HotspotData.cs`:

```csharp
using System;
using UnityEngine;

namespace Signal.Interaction
{
    public enum HotspotType
    {
        Examine,
        PickUp,
        Door,
        Terminal,
        Narration
    }

    [Serializable]
    public class HotspotCondition
    {
        public string RequiredFlag = "";
        public string RequiredItem = "";
        public string BlockedByFlag = "";
    }

    [Serializable]
    public class HotspotAction
    {
        public HotspotType Type;
        [TextArea(2, 5)]
        public string ExamineText = "";
        public string ItemToGrant = "";
        public string ItemToConsume = "";
        public string FlagToSet = "";
        public string TargetScene = "";
        public bool IsNewSection;
        public string NarrativeEntryId = "";
    }
}
```

- [ ] **Step 2: Implement Hotspot MonoBehaviour**

Create `Assets/Scripts/Interaction/Hotspot.cs`:

```csharp
using UnityEngine;
using Signal.Core;

namespace Signal.Interaction
{
    [RequireComponent(typeof(Collider2D))]
    public class Hotspot : MonoBehaviour
    {
        [SerializeField] private HotspotCondition _condition = new();
        [SerializeField] private HotspotAction _action = new();
        [SerializeField] private HotspotAction _altAction = new();
        [SerializeField] private string _altConditionFlag = "";

        [Header("Visual")]
        [SerializeField] private SpriteRenderer _highlight;

        public bool IsAvailable()
        {
            var state = GameManager.Instance.State;

            if (!string.IsNullOrEmpty(_condition.RequiredFlag) && !state.HasFlag(_condition.RequiredFlag))
                return false;
            if (!string.IsNullOrEmpty(_condition.RequiredItem) && !state.HasItem(_condition.RequiredItem))
                return false;
            if (!string.IsNullOrEmpty(_condition.BlockedByFlag) && state.HasFlag(_condition.BlockedByFlag))
                return false;

            return true;
        }

        public HotspotAction GetAction()
        {
            if (!string.IsNullOrEmpty(_altConditionFlag) && GameManager.Instance.State.HasFlag(_altConditionFlag))
                return _altAction;
            return _action;
        }

        public void SetHighlight(bool on)
        {
            if (_highlight != null)
                _highlight.enabled = on;
        }
    }
}
```

- [ ] **Step 3: Implement CursorManager**

Create `Assets/Scripts/Interaction/CursorManager.cs`:

```csharp
using UnityEngine;

namespace Signal.Interaction
{
    public class CursorManager : MonoBehaviour
    {
        public static CursorManager Instance { get; private set; }

        [SerializeField] private Texture2D _defaultCursor;
        [SerializeField] private Texture2D _interactCursor;
        [SerializeField] private Vector2 _hotspot = Vector2.zero;

        private void Awake()
        {
            if (Instance != null && Instance != this)
            {
                Destroy(gameObject);
                return;
            }
            Instance = this;
            DontDestroyOnLoad(gameObject);
        }

        public void SetDefault() => Cursor.SetCursor(_defaultCursor, _hotspot, CursorMode.Auto);
        public void SetInteract() => Cursor.SetCursor(_interactCursor, _hotspot, CursorMode.Auto);
    }
}
```

- [ ] **Step 4: Implement InteractionManager**

Create `Assets/Scripts/Interaction/InteractionManager.cs`:

```csharp
using UnityEngine;
using Signal.Core;
using Signal.Scene;
using Signal.Narrative;
using Signal.Inventory;

namespace Signal.Interaction
{
    public class InteractionManager : MonoBehaviour
    {
        public static InteractionManager Instance { get; private set; }

        private Camera _camera;
        private Hotspot _hoveredHotspot;

        private void Awake()
        {
            if (Instance != null && Instance != this)
            {
                Destroy(gameObject);
                return;
            }
            Instance = this;
            DontDestroyOnLoad(gameObject);
        }

        private void Start()
        {
            _camera = Camera.main;
        }

        private void Update()
        {
            UpdateHover();
            UpdateClick();
        }

        private void UpdateHover()
        {
            Vector2 mousePos = _camera.ScreenToWorldPoint(Input.mousePosition);
            RaycastHit2D hit = Physics2D.Raycast(mousePos, Vector2.zero);

            Hotspot hotspot = null;
            if (hit.collider != null)
                hotspot = hit.collider.GetComponent<Hotspot>();

            if (hotspot != _hoveredHotspot)
            {
                if (_hoveredHotspot != null)
                    _hoveredHotspot.SetHighlight(false);

                _hoveredHotspot = (hotspot != null && hotspot.IsAvailable()) ? hotspot : null;

                if (_hoveredHotspot != null)
                {
                    _hoveredHotspot.SetHighlight(true);
                    CursorManager.Instance?.SetInteract();
                }
                else
                {
                    CursorManager.Instance?.SetDefault();
                }
            }
        }

        private void UpdateClick()
        {
            if (!Input.GetMouseButtonDown(0)) return;
            if (_hoveredHotspot == null) return;

            HotspotAction action = _hoveredHotspot.GetAction();
            ExecuteAction(action);
        }

        private void ExecuteAction(HotspotAction action)
        {
            var state = GameManager.Instance.State;

            if (!string.IsNullOrEmpty(action.ItemToConsume))
                InventoryManager.Instance?.RemoveItem(action.ItemToConsume);

            if (!string.IsNullOrEmpty(action.FlagToSet))
                state.SetFlag(action.FlagToSet);

            if (!string.IsNullOrEmpty(action.ItemToGrant))
                InventoryManager.Instance?.AddItem(action.ItemToGrant);

            switch (action.Type)
            {
                case HotspotType.Examine:
                    NarrativeManager.Instance?.ShowText(action.ExamineText);
                    break;

                case HotspotType.PickUp:
                    NarrativeManager.Instance?.ShowText(action.ExamineText);
                    break;

                case HotspotType.Door:
                    SceneLoader.Instance?.LoadScene(action.TargetScene, action.IsNewSection);
                    break;

                case HotspotType.Terminal:
                case HotspotType.Narration:
                    if (!string.IsNullOrEmpty(action.NarrativeEntryId))
                        NarrativeManager.Instance?.PlayEntry(action.NarrativeEntryId);
                    else
                        NarrativeManager.Instance?.ShowText(action.ExamineText);
                    break;
            }
        }
    }
}
```

- [ ] **Step 5: Verify compilation**

Unity Editor — no console errors. (NarrativeManager reference will produce a warning until Task 7, but won't block compilation since it's a null-conditional call.)

- [ ] **Step 6: Commit**

```bash
git add Assets/Scripts/Interaction/
git commit -m "feat: hotspot interaction system with conditional visibility, alt actions, and cursor management"
```

---

## Task 7: Inventory System

**Files:**
- Create: `Assets/Scripts/Inventory/ItemDefinition.cs`
- Create: `Assets/Scripts/Inventory/InventoryManager.cs`
- Test: `Assets/Tests/EditMode/InventoryManagerTests.cs`

- [ ] **Step 1: Write failing tests**

Create `Assets/Tests/EditMode/InventoryManagerTests.cs`:

```csharp
using NUnit.Framework;
using Signal.Core;

namespace Signal.Tests.EditMode
{
    public class InventoryManagerTests
    {
        private GameState _state;

        [SetUp]
        public void SetUp()
        {
            _state = new GameState();
        }

        [Test]
        public void AddItem_ItemIsPresent()
        {
            _state.AddItem("keycard_a");
            Assert.IsTrue(_state.HasItem("keycard_a"));
        }

        [Test]
        public void RemoveItem_ItemIsGone()
        {
            _state.AddItem("keycard_a");
            _state.RemoveItem("keycard_a");
            Assert.IsFalse(_state.HasItem("keycard_a"));
        }

        [Test]
        public void AddItem_Duplicate_NoDoubleEntry()
        {
            _state.AddItem("keycard_a");
            _state.AddItem("keycard_a");
            Assert.AreEqual(1, _state.Inventory.Count);
        }

        [Test]
        public void HasItem_FalseForMissingItem()
        {
            Assert.IsFalse(_state.HasItem("nonexistent"));
        }

        [Test]
        public void Inventory_SurvivesRoundTrip()
        {
            _state.AddItem("keycard_a");
            _state.AddItem("data_chip_1");
            SaveData data = _state.ToSaveData();

            var restored = new GameState();
            restored.LoadFromSaveData(data);

            Assert.IsTrue(restored.HasItem("keycard_a"));
            Assert.IsTrue(restored.HasItem("data_chip_1"));
            Assert.AreEqual(2, restored.Inventory.Count);
        }
    }
}
```

- [ ] **Step 2: Run tests — verify they pass**

These tests use the `GameState` API implemented in Task 2. They should all pass immediately.

Unity Test Runner → EditMode → Run All.
Expected: All 5 InventoryManager tests pass.

- [ ] **Step 3: Implement ItemDefinition ScriptableObject**

Create `Assets/Scripts/Inventory/ItemDefinition.cs`:

```csharp
using UnityEngine;

namespace Signal.Inventory
{
    [CreateAssetMenu(fileName = "NewItem", menuName = "Signal/Item Definition")]
    public class ItemDefinition : ScriptableObject
    {
        public string ItemId;
        public string DisplayName;
        [TextArea(2, 4)]
        public string Description;
        public Sprite Icon;
    }
}
```

- [ ] **Step 4: Implement InventoryManager (MonoBehaviour bridge to UI)**

Create `Assets/Scripts/Inventory/InventoryManager.cs`:

```csharp
using System;
using System.Collections.Generic;
using UnityEngine;
using Signal.Core;

namespace Signal.Inventory
{
    public class InventoryManager : MonoBehaviour
    {
        public static InventoryManager Instance { get; private set; }

        [SerializeField] private List<ItemDefinition> _allItems = new();

        public event Action OnInventoryChanged;

        private readonly Dictionary<string, ItemDefinition> _itemLookup = new();

        private void Awake()
        {
            if (Instance != null && Instance != this)
            {
                Destroy(gameObject);
                return;
            }
            Instance = this;
            DontDestroyOnLoad(gameObject);

            foreach (var item in _allItems)
                _itemLookup[item.ItemId] = item;
        }

        public void AddItem(string itemId)
        {
            GameManager.Instance.State.AddItem(itemId);
            OnInventoryChanged?.Invoke();
        }

        public void RemoveItem(string itemId)
        {
            GameManager.Instance.State.RemoveItem(itemId);
            OnInventoryChanged?.Invoke();
        }

        public bool HasItem(string itemId) => GameManager.Instance.State.HasItem(itemId);

        public ItemDefinition GetDefinition(string itemId) =>
            _itemLookup.TryGetValue(itemId, out var def) ? def : null;

        public List<ItemDefinition> GetHeldItemDefinitions()
        {
            var result = new List<ItemDefinition>();
            foreach (string id in GameManager.Instance.State.Inventory)
            {
                if (_itemLookup.TryGetValue(id, out var def))
                    result.Add(def);
            }
            return result;
        }
    }
}
```

- [ ] **Step 5: Commit**

```bash
git add Assets/Scripts/Inventory/ Assets/Tests/EditMode/InventoryManagerTests.cs
git commit -m "feat: inventory system with ItemDefinition ScriptableObjects and UI event bridge"
```

---

## Task 8: Narrative Manager and UI

**Files:**
- Create: `Assets/Scripts/Narrative/NarrativeEntry.cs`
- Create: `Assets/Scripts/Narrative/NarrativeManager.cs`
- Create: `Assets/Scripts/Narrative/NarrativeUI.cs`

- [ ] **Step 1: Implement NarrativeEntry ScriptableObject**

Create `Assets/Scripts/Narrative/NarrativeEntry.cs`:

```csharp
using UnityEngine;

namespace Signal.Narrative
{
    [CreateAssetMenu(fileName = "NewNarrative", menuName = "Signal/Narrative Entry")]
    public class NarrativeEntry : ScriptableObject
    {
        public string EntryId;

        [Header("Default Content")]
        [TextArea(3, 8)]
        public string Text;
        public AudioClip VoiceClip;

        [Header("Alternative Content (shown when AltConditionFlag is set)")]
        public string AltConditionFlag;
        [TextArea(3, 8)]
        public string AltText;
        public AudioClip AltVoiceClip;

        [Header("Effects")]
        public string FlagToSet;
    }
}
```

- [ ] **Step 2: Implement NarrativeUI**

Create `Assets/Scripts/Narrative/NarrativeUI.cs`:

```csharp
using System.Collections;
using UnityEngine;
using UnityEngine.UI;
using TMPro;

namespace Signal.Narrative
{
    public class NarrativeUI : MonoBehaviour
    {
        [SerializeField] private GameObject _panel;
        [SerializeField] private TextMeshProUGUI _textDisplay;
        [SerializeField] private float _charDelay = 0.03f;

        private Coroutine _typewriterRoutine;
        private bool _skipRequested;
        private bool _isDisplaying;

        public bool IsDisplaying => _isDisplaying;

        public void Show(string text)
        {
            _panel.SetActive(true);
            _isDisplaying = true;
            _skipRequested = false;

            if (_typewriterRoutine != null)
                StopCoroutine(_typewriterRoutine);

            _typewriterRoutine = StartCoroutine(Typewriter(text));
        }

        public void Hide()
        {
            _panel.SetActive(false);
            _isDisplaying = false;
            _textDisplay.text = "";

            if (_typewriterRoutine != null)
            {
                StopCoroutine(_typewriterRoutine);
                _typewriterRoutine = null;
            }
        }

        public void RequestSkip()
        {
            _skipRequested = true;
        }

        private IEnumerator Typewriter(string fullText)
        {
            _textDisplay.text = "";

            foreach (char c in fullText)
            {
                if (_skipRequested)
                {
                    _textDisplay.text = fullText;
                    break;
                }

                _textDisplay.text += c;
                yield return new WaitForSeconds(_charDelay);
            }

            _typewriterRoutine = null;

            // Wait for click to dismiss
            yield return new WaitUntil(() => Input.GetMouseButtonDown(0));
            Hide();
        }
    }
}
```

- [ ] **Step 3: Implement NarrativeManager**

Create `Assets/Scripts/Narrative/NarrativeManager.cs`:

```csharp
using System.Collections.Generic;
using UnityEngine;
using Signal.Core;

namespace Signal.Narrative
{
    public class NarrativeManager : MonoBehaviour
    {
        public static NarrativeManager Instance { get; private set; }

        [SerializeField] private NarrativeUI _narrativeUI;
        [SerializeField] private AudioSource _voiceSource;
        [SerializeField] private List<NarrativeEntry> _allEntries = new();

        private readonly Dictionary<string, NarrativeEntry> _entryLookup = new();

        private void Awake()
        {
            if (Instance != null && Instance != this)
            {
                Destroy(gameObject);
                return;
            }
            Instance = this;
            DontDestroyOnLoad(gameObject);

            foreach (var entry in _allEntries)
                _entryLookup[entry.EntryId] = entry;
        }

        public void ShowText(string text)
        {
            _narrativeUI.Show(text);
        }

        public void PlayEntry(string entryId)
        {
            if (!_entryLookup.TryGetValue(entryId, out var entry))
            {
                Debug.LogWarning($"Narrative entry not found: {entryId}");
                return;
            }

            var state = GameManager.Instance.State;
            bool useAlt = !string.IsNullOrEmpty(entry.AltConditionFlag) && state.HasFlag(entry.AltConditionFlag);

            string text = useAlt ? entry.AltText : entry.Text;
            AudioClip clip = useAlt ? entry.AltVoiceClip : entry.VoiceClip;

            _narrativeUI.Show(text);

            if (clip != null)
            {
                _voiceSource.Stop();
                _voiceSource.clip = clip;
                _voiceSource.Play();
            }

            if (!string.IsNullOrEmpty(entry.FlagToSet))
                state.SetFlag(entry.FlagToSet);
        }

        private void Update()
        {
            if (_narrativeUI.IsDisplaying && Input.GetMouseButtonDown(0))
                _narrativeUI.RequestSkip();
        }
    }
}
```

- [ ] **Step 4: Install TextMeshPro if not already present**

In Unity: Window → Package Manager → Unity Registry → TextMeshPro (likely already installed with URP template). If prompted, import TMP Essential Resources.

- [ ] **Step 5: Create NarrativePanel prefab**

In Unity Editor:
1. Create Canvas (GameObject → UI → Canvas). Name it `NarrativeCanvas`. Sort Order: `100`.
2. Add child: Panel (UI → Panel). Name it `NarrativePanel`. Anchor to bottom, height ~120px, dark semi-transparent background.
3. Add child to panel: TextMeshPro - Text (UI). Name it `NarrativeText`. Anchor stretch-fill with padding. Font size 14, white, left-aligned.
4. Add `NarrativeUI` component to `NarrativeCanvas`. Wire up `_panel` → NarrativePanel, `_textDisplay` → NarrativeText.
5. Add `AudioSource` component to `NarrativeCanvas`. Uncheck "Play On Awake".
6. Add `NarrativeManager` component to `NarrativeCanvas`. Wire up `_narrativeUI` and `_voiceSource`.
7. Set NarrativePanel inactive by default.
8. Drag into `Assets/Prefabs/NarrativePanel.prefab`.

- [ ] **Step 6: Commit**

```bash
git add Assets/Scripts/Narrative/
git commit -m "feat: narrative system with typewriter text, voice playback, and flag-conditional content"
```

---

## Task 9: Audio Manager

**Files:**
- Create: `Assets/Scripts/Audio/AudioManager.cs`

- [ ] **Step 1: Implement AudioManager**

Create `Assets/Scripts/Audio/AudioManager.cs`:

```csharp
using System.Collections;
using UnityEngine;

namespace Signal.Audio
{
    public class AudioManager : MonoBehaviour
    {
        public static AudioManager Instance { get; private set; }

        [SerializeField] private AudioSource _musicSource;
        [SerializeField] private AudioSource _ambienceSource;
        [SerializeField] private AudioSource _sfxSource;
        [SerializeField] private float _crossfadeDuration = 1.5f;

        private void Awake()
        {
            if (Instance != null && Instance != this)
            {
                Destroy(gameObject);
                return;
            }
            Instance = this;
            DontDestroyOnLoad(gameObject);
        }

        public void PlayMusic(AudioClip clip)
        {
            if (_musicSource.clip == clip) return;
            StartCoroutine(CrossfadeSource(_musicSource, clip));
        }

        public void PlayAmbience(AudioClip clip)
        {
            if (_ambienceSource.clip == clip) return;
            StartCoroutine(CrossfadeSource(_ambienceSource, clip));
        }

        public void PlaySFX(AudioClip clip)
        {
            _sfxSource.PlayOneShot(clip);
        }

        public void StopMusic() => StartCoroutine(FadeOut(_musicSource));
        public void StopAmbience() => StartCoroutine(FadeOut(_ambienceSource));

        private IEnumerator CrossfadeSource(AudioSource source, AudioClip newClip)
        {
            float startVolume = source.volume;

            if (source.isPlaying)
            {
                yield return FadeOut(source);
            }

            source.clip = newClip;
            source.volume = 0f;
            source.Play();

            float elapsed = 0f;
            while (elapsed < _crossfadeDuration)
            {
                elapsed += Time.deltaTime;
                source.volume = Mathf.Lerp(0f, startVolume, elapsed / _crossfadeDuration);
                yield return null;
            }
            source.volume = startVolume;
        }

        private IEnumerator FadeOut(AudioSource source)
        {
            float startVolume = source.volume;
            float elapsed = 0f;

            while (elapsed < _crossfadeDuration)
            {
                elapsed += Time.deltaTime;
                source.volume = Mathf.Lerp(startVolume, 0f, elapsed / _crossfadeDuration);
                yield return null;
            }

            source.Stop();
            source.volume = startVolume;
        }
    }
}
```

- [ ] **Step 2: Verify compilation**

Unity Editor — no console errors.

- [ ] **Step 3: Commit**

```bash
git add Assets/Scripts/Audio/AudioManager.cs
git commit -m "feat: AudioManager with crossfading music, ambience, and SFX"
```

---

## Task 10: UI — Main Menu

**Files:**
- Create: `Assets/Scripts/UI/MainMenuUI.cs`
- Create: `Assets/Scripts/UI/SaveSlotUI.cs`
- Create: `Assets/Scenes/MainMenu.unity`

- [ ] **Step 1: Implement SaveSlotUI**

Create `Assets/Scripts/UI/SaveSlotUI.cs`:

```csharp
using System;
using UnityEngine;
using UnityEngine.UI;
using TMPro;
using Signal.Core;

namespace Signal.UI
{
    public class SaveSlotUI : MonoBehaviour
    {
        [SerializeField] private Transform _slotContainer;
        [SerializeField] private GameObject _slotButtonPrefab;

        private Action<int> _onSlotSelected;

        public void Show(Action<int> onSlotSelected, bool showEmpty = true)
        {
            _onSlotSelected = onSlotSelected;
            gameObject.SetActive(true);
            PopulateSlots(showEmpty);
        }

        public void Hide()
        {
            gameObject.SetActive(false);
        }

        private void PopulateSlots(bool showEmpty)
        {
            foreach (Transform child in _slotContainer)
                Destroy(child.gameObject);

            var saveSystem = GameManager.Instance.SaveSystem;

            for (int i = 0; i < 5; i++)
            {
                bool exists = saveSystem.SlotExists(i);
                if (!exists && !showEmpty) continue;

                int slotIndex = i;
                GameObject button = Instantiate(_slotButtonPrefab, _slotContainer);
                var text = button.GetComponentInChildren<TextMeshProUGUI>();

                if (exists)
                {
                    SaveData data = saveSystem.Load(i);
                    text.text = $"Slot {i + 1}: {data.CurrentScene}";
                }
                else
                {
                    text.text = $"Slot {i + 1}: Empty";
                }

                button.GetComponent<Button>().onClick.AddListener(() =>
                {
                    _onSlotSelected?.Invoke(slotIndex);
                    Hide();
                });
            }
        }
    }
}
```

- [ ] **Step 2: Implement MainMenuUI**

Create `Assets/Scripts/UI/MainMenuUI.cs`:

```csharp
using UnityEngine;
using UnityEngine.UI;
using Signal.Core;
using Signal.Scene;

namespace Signal.UI
{
    public class MainMenuUI : MonoBehaviour
    {
        [SerializeField] private Button _newGameButton;
        [SerializeField] private Button _loadGameButton;
        [SerializeField] private Button _quitButton;
        [SerializeField] private SaveSlotUI _saveSlotUI;
        [SerializeField] private string _firstSceneName = "Section1_Hub_Room1";

        private void Start()
        {
            _newGameButton.onClick.AddListener(OnNewGame);
            _loadGameButton.onClick.AddListener(OnLoadGame);
            _quitButton.onClick.AddListener(OnQuit);
            _saveSlotUI.Hide();
        }

        private void OnNewGame()
        {
            GameManager.Instance.NewGame();
            SceneLoader.Instance.LoadScene(_firstSceneName, isNewSection: true);
        }

        private void OnLoadGame()
        {
            _saveSlotUI.Show(OnLoadSlotSelected, showEmpty: false);
        }

        private void OnLoadSlotSelected(int slot)
        {
            if (GameManager.Instance.LoadFromSlot(slot))
            {
                string scene = GameManager.Instance.State.CurrentScene;
                SceneLoader.Instance.LoadScene(scene);
            }
        }

        private void OnQuit()
        {
            #if UNITY_EDITOR
            UnityEditor.EditorApplication.isPlaying = false;
            #else
            Application.Quit();
            #endif
        }
    }
}
```

- [ ] **Step 3: Create MainMenu scene**

In Unity Editor:
1. File → New Scene → Basic 2D. Save as `Assets/Scenes/MainMenu.unity`.
2. Set camera background to black.
3. Create a Canvas with:
   - Title text: "SIGNAL" (large, centered upper third)
   - Three buttons stacked vertically in center: "New Game", "Load Game", "Quit"
   - A child panel for `SaveSlotUI` (initially inactive) with a vertical layout and slot button prefab
4. Add `MainMenuUI` component to the Canvas. Wire up button and slot references.
5. Ensure `GameManager` prefab and `SceneLoader`/`TransitionOverlay` prefab are in the scene (or use a bootstrap scene pattern — simplest: just place them in MainMenu and they persist via DontDestroyOnLoad).

- [ ] **Step 4: Add scenes to build settings**

File → Build Settings → Add Open Scenes. Add `MainMenu` as index 0. (Game scenes will be added as they're created.)

- [ ] **Step 5: Commit**

```bash
git add Assets/Scripts/UI/ Assets/Scenes/MainMenu.unity
git commit -m "feat: main menu with new game, load game (5 slots), and quit"
```

---

## Task 11: UI — Pause Menu and Inventory Display

**Files:**
- Create: `Assets/Scripts/UI/PauseMenuUI.cs`
- Create: `Assets/Scripts/UI/InventoryUI.cs`

- [ ] **Step 1: Implement PauseMenuUI**

Create `Assets/Scripts/UI/PauseMenuUI.cs`:

```csharp
using UnityEngine;
using UnityEngine.UI;
using UnityEngine.SceneManagement;
using Signal.Core;

namespace Signal.UI
{
    public class PauseMenuUI : MonoBehaviour
    {
        [SerializeField] private GameObject _pausePanel;
        [SerializeField] private Button _resumeButton;
        [SerializeField] private Button _saveButton;
        [SerializeField] private Button _quitToMenuButton;
        [SerializeField] private SaveSlotUI _saveSlotUI;
        [SerializeField] private string _mainMenuScene = "MainMenu";

        private bool _isPaused;

        private void Start()
        {
            _resumeButton.onClick.AddListener(Resume);
            _saveButton.onClick.AddListener(OnSave);
            _quitToMenuButton.onClick.AddListener(OnQuitToMenu);
            _pausePanel.SetActive(false);
            _saveSlotUI.Hide();
        }

        private void Update()
        {
            if (Input.GetKeyDown(KeyCode.Escape))
            {
                if (_isPaused) Resume();
                else Pause();
            }
        }

        private void Pause()
        {
            _isPaused = true;
            _pausePanel.SetActive(true);
            Time.timeScale = 0f;
        }

        private void Resume()
        {
            _isPaused = false;
            _pausePanel.SetActive(false);
            _saveSlotUI.Hide();
            Time.timeScale = 1f;
        }

        private void OnSave()
        {
            _saveSlotUI.Show(OnSaveSlotSelected, showEmpty: true);
        }

        private void OnSaveSlotSelected(int slot)
        {
            GameManager.Instance.SaveToSlot(slot);
        }

        private void OnQuitToMenu()
        {
            Time.timeScale = 1f;
            SceneManager.LoadScene(_mainMenuScene);
        }
    }
}
```

- [ ] **Step 2: Implement InventoryUI**

Create `Assets/Scripts/UI/InventoryUI.cs`:

```csharp
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;
using Signal.Inventory;

namespace Signal.UI
{
    public class InventoryUI : MonoBehaviour
    {
        [SerializeField] private GameObject _inventoryBar;
        [SerializeField] private Transform _slotContainer;
        [SerializeField] private GameObject _itemSlotPrefab;
        [SerializeField] private KeyCode _toggleKey = KeyCode.Tab;

        private bool _isVisible;

        private void Start()
        {
            _inventoryBar.SetActive(false);
            if (InventoryManager.Instance != null)
                InventoryManager.Instance.OnInventoryChanged += Refresh;
        }

        private void OnDestroy()
        {
            if (InventoryManager.Instance != null)
                InventoryManager.Instance.OnInventoryChanged -= Refresh;
        }

        private void Update()
        {
            if (Input.GetKeyDown(_toggleKey))
            {
                _isVisible = !_isVisible;
                _inventoryBar.SetActive(_isVisible);
                if (_isVisible) Refresh();
            }
        }

        private void Refresh()
        {
            foreach (Transform child in _slotContainer)
                Destroy(child.gameObject);

            List<ItemDefinition> items = InventoryManager.Instance.GetHeldItemDefinitions();
            foreach (var item in items)
            {
                GameObject slot = Instantiate(_itemSlotPrefab, _slotContainer);
                var image = slot.GetComponentInChildren<Image>();
                if (image != null && item.Icon != null)
                    image.sprite = item.Icon;
            }
        }
    }
}
```

- [ ] **Step 3: Verify compilation**

Unity Editor — no console errors.

- [ ] **Step 4: Commit**

```bash
git add Assets/Scripts/UI/PauseMenuUI.cs Assets/Scripts/UI/InventoryUI.cs
git commit -m "feat: pause menu with save/quit and toggle inventory bar"
```

---

## Task 12: Room Scene Setup (SceneAudio Helper)

**Files:**
- Create: `Assets/Scripts/Audio/SceneAudio.cs`

A per-scene component that tells the AudioManager what ambience/music to play when this room loads.

- [ ] **Step 1: Implement SceneAudio**

Create `Assets/Scripts/Audio/SceneAudio.cs`:

```csharp
using UnityEngine;

namespace Signal.Audio
{
    public class SceneAudio : MonoBehaviour
    {
        [SerializeField] private AudioClip _ambienceClip;
        [SerializeField] private AudioClip _musicClip;

        private void Start()
        {
            if (AudioManager.Instance == null) return;

            if (_ambienceClip != null)
                AudioManager.Instance.PlayAmbience(_ambienceClip);

            if (_musicClip != null)
                AudioManager.Instance.PlayMusic(_musicClip);
        }
    }
}
```

- [ ] **Step 2: Commit**

```bash
git add Assets/Scripts/Audio/SceneAudio.cs
git commit -m "feat: SceneAudio component for per-room ambience and music"
```

---

## Task 13: Vertical Slice — Hub Section Prototype

**Files:**
- Create: `Assets/Scenes/Section1_Hub_Room1.unity`
- Create: `Assets/Scenes/Section1_Hub_Room2.unity`
- Create: `Assets/Scenes/Section1_Hub_Room3.unity`
- Create: `Assets/Data/Narrative/hub_reboot_01.asset` (and others)
- Create: `Assets/Data/Items/keycard_hub.asset`

This task wires up all the systems into a playable 3-room prototype. Use placeholder art (solid color rectangles, basic shapes) — real art comes later.

- [ ] **Step 1: Create placeholder background sprites**

In Unity:
1. Create 3 solid color sprites (320x180) in any image editor or use Unity's built-in sprite creator:
   - Room 1 (Reboot Bay): Dark blue-grey
   - Room 2 (Corridor): Slightly lighter blue
   - Room 3 (Power Room): Blue with orange accent
2. Save to `Assets/Art/Backgrounds/` as `hub_room1_placeholder.png`, `hub_room2_placeholder.png`, `hub_room3_placeholder.png`.

- [ ] **Step 2: Create test ItemDefinition**

In Unity: Right-click `Assets/Data/Items/` → Create → Signal → Item Definition.
- ItemId: `keycard_hub`
- DisplayName: `Hub Keycard`
- Description: `A standard issue keycard for the Hub section.`
- Icon: (leave empty for now, or use a placeholder sprite)

- [ ] **Step 3: Create test NarrativeEntry assets**

In Unity: Right-click `Assets/Data/Narrative/` → Create → Signal → Narrative Entry.

Entry 1:
- EntryId: `hub_reboot_01`
- Text: `"Systems initializing... ARIA unit 7 online. Directive received: Restore station power. Proceed to main corridor."`
- FlagToSet: (empty)

Entry 2:
- EntryId: `hub_optional_terminal`
- Text: `"Maintenance log 4471: Routine diagnostic. All crew accounted for. No anomalies."`
- AltConditionFlag: (empty for now)
- FlagToSet: `found_hub_log_01`

- [ ] **Step 4: Build Room 1 scene (Reboot Bay)**

Create `Assets/Scenes/Section1_Hub_Room1.unity`:
1. New 2D scene. Camera with Pixel Perfect component (same settings as Task 1).
2. Add background sprite (hub_room1_placeholder).
3. Add hotspots:
   - **Terminal hotspot** (BoxCollider2D, positioned center-right):
     - Type: Narration
     - NarrativeEntryId: `hub_reboot_01`
     - FlagToSet: (empty — this is the intro narration)
   - **Door hotspot** (BoxCollider2D, positioned right edge):
     - Type: Door
     - TargetScene: `Section1_Hub_Room2`
   - **Optional terminal** (BoxCollider2D, positioned left):
     - Type: Narration
     - NarrativeEntryId: `hub_optional_terminal`
4. Add `SceneAudio` component to a root object (leave clips empty for now).
5. Ensure persistent managers (GameManager, SceneLoader, NarrativeManager, InteractionManager, CursorManager, AudioManager) are either in the scene or use a bootstrap/autoload pattern.

- [ ] **Step 5: Build Room 2 scene (Corridor)**

Create `Assets/Scenes/Section1_Hub_Room2.unity`:
1. Background: hub_room2_placeholder.
2. Hotspots:
   - **Door back** → TargetScene: `Section1_Hub_Room1`
   - **Keycard pickup** (on a desk/floor):
     - Type: PickUp
     - ItemToGrant: `keycard_hub`
     - ExamineText: `"A keycard. Might open the power room."`
     - FlagToSet: `picked_up_hub_keycard`
     - Condition.BlockedByFlag: `picked_up_hub_keycard` (disappears after pickup)
   - **Door forward** → TargetScene: `Section1_Hub_Room3`
     - Condition.RequiredItem: `keycard_hub`

- [ ] **Step 6: Build Room 3 scene (Power Room)**

Create `Assets/Scenes/Section1_Hub_Room3.unity`:
1. Background: hub_room3_placeholder.
2. Hotspots:
   - **Door back** → TargetScene: `Section1_Hub_Room2`
   - **Power console**:
     - Type: Terminal
     - ExamineText: `"Hub power restored. Life support systems coming online. Section 2 access unlocked."`
     - FlagToSet: `hub_power_restored`
     - (In a full build, this would also call `GameManager.Instance.State.SetSectionPowered(1)` — for the prototype, the flag is sufficient)

- [ ] **Step 7: Add all scenes to Build Settings**

File → Build Settings. Scene list:
0. MainMenu
1. Section1_Hub_Room1
2. Section1_Hub_Room2
3. Section1_Hub_Room3

- [ ] **Step 8: Playtest the vertical slice**

Play from MainMenu:
1. Click "New Game" → fades to Room 1
2. Click intro terminal → narration plays with typewriter text
3. Click optional terminal → different narration, sets flag
4. Click door → fades to Room 2
5. Pick up keycard → inventory updates, item disappears
6. Press Tab → inventory bar shows keycard
7. Click locked door → opens (keycard auto-used), fades to Room 3
8. Click power console → narration plays, flag set
9. Press Escape → pause menu, save to slot, resume
10. Quit to menu → load game → resume from saved state

- [ ] **Step 9: Commit**

```bash
git add Assets/Scenes/ Assets/Data/ Assets/Art/Backgrounds/
git commit -m "feat: playable Hub vertical slice — 3 rooms, hotspots, inventory, narration, save/load"
```

---

## Task 14: Final Wiring and Polish Pass

- [ ] **Step 1: Create a bootstrap/autoload pattern**

To avoid placing manager prefabs in every scene, create a simple bootstrap:

Create `Assets/Scripts/Core/Bootstrap.cs`:

```csharp
using UnityEngine;

namespace Signal.Core
{
    public static class Bootstrap
    {
        [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.BeforeSceneLoad)]
        private static void Init()
        {
            var prefab = Resources.Load<GameObject>("Managers");
            if (prefab != null && GameManager.Instance == null)
            {
                var instance = Object.Instantiate(prefab);
                Object.DontDestroyOnLoad(instance);
            }
        }
    }
}
```

Then create a `Managers` prefab containing GameManager, SceneLoader, TransitionOverlay, InteractionManager, CursorManager, NarrativeManager, NarrativeUI, AudioManager, InventoryManager, PauseMenuUI, and InventoryUI. Place it in `Assets/Resources/Managers.prefab`.

- [ ] **Step 2: Remove duplicate managers from individual scenes**

Delete any manager GameObjects that were placed directly in Room scenes — the bootstrap handles it.

- [ ] **Step 3: Run full playtest**

Play through the entire vertical slice from MainMenu. Verify:
- All transitions work
- Narration displays and dismisses
- Inventory works (pickup, display, auto-use on door)
- Save/load round-trips correctly
- Pause menu works
- No console errors

- [ ] **Step 4: Commit**

```bash
git add Assets/Scripts/Core/Bootstrap.cs Assets/Resources/
git commit -m "feat: bootstrap autoload for persistent managers across all scenes"
```

- [ ] **Step 5: Push to GitHub**

```bash
git push -u origin main
```

---

## Task 15: Ending System

**Files:**
- Create: `Assets/Scripts/Core/EndingEvaluator.cs`
- Test: `Assets/Tests/EditMode/EndingEvaluatorTests.cs`

- [ ] **Step 1: Write failing tests**

Create `Assets/Tests/EditMode/EndingEvaluatorTests.cs`:

```csharp
using NUnit.Framework;
using Signal.Core;

namespace Signal.Tests.EditMode
{
    public class EndingEvaluatorTests
    {
        private GameState _state;

        [SetUp]
        public void SetUp()
        {
            _state = new GameState();
            _state.RegisterTotalOptionalFlags(10);
        }

        [Test]
        public void NoFlags_ReturnsEndingA()
        {
            Assert.AreEqual(Ending.Escape, EndingEvaluator.Evaluate(_state));
        }

        [Test]
        public void SixtyPercentFlags_ReturnsEndingB()
        {
            for (int i = 0; i < 6; i++)
                _state.SetFlag($"flag_{i}");
            Assert.AreEqual(Ending.Truth, EndingEvaluator.Evaluate(_state));
        }

        [Test]
        public void NinetyPercentFlags_WithoutMirror_ReturnsEndingB()
        {
            for (int i = 0; i < 9; i++)
                _state.SetFlag($"flag_{i}");
            Assert.AreEqual(Ending.Truth, EndingEvaluator.Evaluate(_state));
        }

        [Test]
        public void NinetyPercentFlags_WithMirror_ReturnsEndingC()
        {
            for (int i = 0; i < 9; i++)
                _state.SetFlag($"flag_{i}");
            _state.SetFlag("saw_reflection");
            Assert.AreEqual(Ending.Confrontation, EndingEvaluator.Evaluate(_state));
        }

        [Test]
        public void FiftyPercentFlags_ReturnsEndingA()
        {
            for (int i = 0; i < 5; i++)
                _state.SetFlag($"flag_{i}");
            Assert.AreEqual(Ending.Escape, EndingEvaluator.Evaluate(_state));
        }
    }
}
```

- [ ] **Step 2: Run tests — verify they fail**

Unity Test Runner → EditMode → Run All.
Expected: Compilation error — `EndingEvaluator` and `Ending` don't exist.

- [ ] **Step 3: Implement EndingEvaluator**

Create `Assets/Scripts/Core/EndingEvaluator.cs`:

```csharp
namespace Signal.Core
{
    public enum Ending
    {
        Escape,
        Truth,
        Confrontation
    }

    public static class EndingEvaluator
    {
        private const float TruthThreshold = 0.6f;
        private const float ConfrontationThreshold = 0.9f;
        private const string MirrorFlag = "saw_reflection";

        public static Ending Evaluate(GameState state)
        {
            float ratio = state.FlagRatio;

            if (ratio >= ConfrontationThreshold && state.HasFlag(MirrorFlag))
                return Ending.Confrontation;

            if (ratio >= TruthThreshold)
                return Ending.Truth;

            return Ending.Escape;
        }
    }
}
```

- [ ] **Step 4: Run tests — verify they pass**

Unity Test Runner → EditMode → Run All.
Expected: All 5 EndingEvaluator tests pass.

- [ ] **Step 5: Commit**

```bash
git add Assets/Scripts/Core/EndingEvaluator.cs Assets/Tests/EditMode/EndingEvaluatorTests.cs
git commit -m "feat: ending evaluator — 3 endings based on flag ratio and mirror chain"
```

---

## Task 16: Flag-Driven Environmental State Changes

**Files:**
- Create: `Assets/Scripts/Interaction/FlagToggle.cs`

A simple component placed on any GameObject in a room scene. It shows/hides or swaps the object based on whether a discovery flag is set. This handles the spec requirement: "a door that's open instead of closed, a terminal that shows different data, a room that looks different."

- [ ] **Step 1: Implement FlagToggle**

Create `Assets/Scripts/Interaction/FlagToggle.cs`:

```csharp
using UnityEngine;
using Signal.Core;

namespace Signal.Interaction
{
    public class FlagToggle : MonoBehaviour
    {
        [SerializeField] private string _flag;
        [SerializeField] private Mode _mode = Mode.ShowWhenSet;
        [SerializeField] private GameObject _altObject;

        public enum Mode
        {
            ShowWhenSet,
            HideWhenSet,
            SwapWhenSet
        }

        private void Start()
        {
            Apply();
        }

        private void Apply()
        {
            bool flagSet = GameManager.Instance != null && GameManager.Instance.State.HasFlag(_flag);

            switch (_mode)
            {
                case Mode.ShowWhenSet:
                    gameObject.SetActive(flagSet);
                    break;
                case Mode.HideWhenSet:
                    gameObject.SetActive(!flagSet);
                    break;
                case Mode.SwapWhenSet:
                    gameObject.SetActive(!flagSet);
                    if (_altObject != null)
                        _altObject.SetActive(flagSet);
                    break;
            }
        }
    }
}
```

Usage: In a room scene, place two door sprites — `door_closed` and `door_open`. On `door_closed`, add `FlagToggle` with mode `SwapWhenSet`, flag `hub_power_restored`, and `_altObject` pointing to `door_open`. When the player enters the room, the correct door state shows based on what they've done.

- [ ] **Step 2: Verify compilation**

Unity Editor — no console errors.

- [ ] **Step 3: Commit**

```bash
git add Assets/Scripts/Interaction/FlagToggle.cs
git commit -m "feat: FlagToggle component for flag-driven environmental state changes"
```

---

## Scope Notes

This plan builds the **complete technical framework** through a playable vertical slice. The following spec requirements are **content-layer work** that builds on this framework and will be planned separately once the framework is proven:

- **Sections 2–5 room content** (scenes, art, hotspots, narrative entries)
- **Mirror chain encounters** (uses existing Hotspot + FlagToggle + NarrativeEntry systems)
- **Alternative puzzle solutions** (uses existing alt-action hotspots and flag conditions)
- **Story writing and voice recording** (feeds into NarrativeEntry ScriptableObjects)
- **Art asset creation** (AI generation workflow, pixel art backgrounds)
- **Audio asset creation** (ambience, music, SFX sourcing)
- **Ending scenes** (uses EndingEvaluator to determine which ending scene to load)
- **Steam build configuration and publishing**
