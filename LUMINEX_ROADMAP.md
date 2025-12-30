# Luminex App - Development Roadmap

## Overview
Luminex is an AI-powered image generation app with Supabase-backed styles and categories. Users can create artwork from text prompts using various art styles.

## Architecture

### Data Flow
1. **Styles & Categories** → Fetched from Supabase on app launch
2. **Image Generation** → Firebase AI (Gemini) with style prompt modifiers
3. **Local Storage** → SwiftData for generated images
4. **Credits** → Managed via SupabaseKit

### Tab Structure
1. **Home** - Discover featured styles and categories
2. **Search** - Search for styles (TODO)
3. **Create** - Generate images with prompts and styles
4. **Gallery** - View saved creations
5. **Profile** - Settings and account

---

## Completed Features ✅

### Phase 1: Core Architecture
- [x] Supabase models for `Style` and `StyleCategory`
- [x] `StylesManager` for fetching and caching styles
- [x] `AspectRatio` enum with premium flags
- [x] Updated `GeneratedImage` SwiftData model
- [x] `ImageAIManager` for AI generation

### Phase 2: UI Implementation
- [x] `HomeView` - Featured styles, categories, premium badge
- [x] `CreateView` - Artwork size, prompt input, style selection
- [x] `StylePickerSheet` - Search, recently used, premium, newly added
- [x] `AllStylesView` - Grid of all styles
- [x] `GalleryView` - Image history with filters
- [x] `ImageDetailView` - Full image with actions

### Phase 3: Integration
- [x] 5-tab `ContentView` layout
- [x] Parallel fetch of app options and styles on launch
- [x] Recently used styles tracking (UserDefaults)

---

## Next Steps ⏭️

### Phase 4: Polish
- [ ] Search tab implementation
- [ ] Prompt history feature
- [ ] Style detail view (show examples, use in creation)
- [ ] Loading states and skeleton views
- [ ] Error handling improvements
- [ ] Analytics events

### Phase 5: Premium Features
- [ ] Premium aspect ratio gating
- [ ] Premium style access control
- [ ] Subscription prompts

### Phase 6: Advanced Features
- [ ] Reference image upload
- [ ] Style transfer tab
- [ ] Image enhancement
- [ ] Generation history (prompt reuse)

---

## Supabase Setup

### Tables Required

```sql
-- Style Categories
CREATE TABLE style_categories (
  id SERIAL PRIMARY KEY,
  name TEXT NOT NULL,
  display_order INT DEFAULT 0,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Styles
CREATE TABLE styles (
  id SERIAL PRIMARY KEY,
  name TEXT NOT NULL,
  prompt_modifier TEXT NOT NULL,
  cover_image_url TEXT,
  category_id INT REFERENCES style_categories(id),
  is_premium BOOLEAN DEFAULT FALSE,
  is_featured BOOLEAN DEFAULT FALSE,
  display_order INT DEFAULT 0,
  created_at TIMESTAMPTZ DEFAULT NOW()
);
```

### Sample Data

```sql
-- Categories
INSERT INTO style_categories (name, display_order) VALUES
('Fantasy', 1),
('Portraits', 2),
('Abstract', 3),
('Vintage', 4);

-- Styles
INSERT INTO styles (name, prompt_modifier, category_id, is_premium, is_featured, display_order) VALUES
('Fantasy World', 'In a magical fantasy world style, ethereal lighting, mystical atmosphere', 1, false, true, 1),
('Anime Portrait', 'In anime art style, vibrant colors, expressive features, Japanese animation aesthetic', 2, false, true, 2),
('Cyberpunk', 'In cyberpunk style, neon lights, futuristic city, high-tech low-life aesthetic', 1, true, true, 3),
('Oil Painting', 'In classical oil painting style, visible brushstrokes, rich textures', 3, false, false, 4);
```

---

## File Changes Log

| Date | Files | Changes |
|------|-------|---------|
| Dec 27, 2025 | Models/* | Created Style, StyleCategory, AspectRatio models |
| Dec 27, 2025 | StylesManager.swift | Created Supabase styles manager |
| Dec 27, 2025 | UI/* | Created HomeView, CreateView, StylePickerSheet, AllStylesView |
| Dec 27, 2025 | ContentView.swift | Updated to 5-tab structure |
| Dec 27, 2025 | ImageAIManager.swift | Updated for new models |

---

**Last Updated**: December 27, 2025
