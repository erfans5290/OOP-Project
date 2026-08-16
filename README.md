# OOP-Project
C++ Object Oriented Programming Project
          if (showProperties && currentState == AppState::WORKSPACE) {
                if (e.type == SDL_TEXTINPUT) {
                    if (propertiesField == 0) propertyLabelBuffer += e.text.text;
                    else propertyValueBuffer += e.text.text;
                    continue;
                }
                if (e.type == SDL_KEYDOWN && e.key.keysym.sym == SDLK_BACKSPACE) {
                    std::string& active = (propertiesField == 0) ? propertyLabelBuffer : propertyValueBuffer;
                    if (!active.empty()) active.pop_back();
                    continue;
                }
                if (e.type == SDL_KEYDOWN && e.key.keysym.sym == SDLK_RETURN) {
                    applyProperties();
                    continue;
                }
                if (e.type == SDL_KEYDOWN && e.key.keysym.sym == SDLK_ESCAPE) {
                    closeProperties();
                    continue;
                }
            }

            if (currentState == AppState::PICK_DEVICES_DIALOG) {
                if (e.type == SDL_TEXTINPUT) {
                    searchQuery += e.text.text;
                    selectedLibraryIndex = -1;
                }
                else if (e.type == SDL_KEYDOWN && e.key.keysym.sym == SDLK_BACKSPACE && !searchQuery.empty()) {
                    searchQuery.pop_back();
                    selectedLibraryIndex = -1;
                }
            }

            if (e.type == SDL_MOUSEMOTION) {
                mouseX = e.motion.x; mouseY = e.motion.y;
                if (currentState == AppState::WORKSPACE) {
                    worldX = (mouseX - cameraX) / zoom;
                    worldY = (mouseY - cameraY) / zoom;
                    snappedWorldX = std::round(worldX / GRID_SIZE) * GRID_SIZE;
                    snappedWorldY = std::round(worldY / GRID_SIZE) * GRID_SIZE;

                    if (isPanning) {
                        cameraX = camStartX + (mouseX - panStartX);
                        cameraY = camStartY + (mouseY - panStartY);
                    }

                    // منطق نرمِ جابجایی قطعات (Snapping در هنگام Drag - آیتم 3.4)
                    if (isDragging && mouseX > SIDEBAR_WIDTH) {
                        float deltaWorldX = worldX - dragStartWorldX;
                        float deltaWorldY = worldY - dragStartWorldY;

                        for (auto& comp : canvasComponents) {
                            if (comp.isSelected) {
                                float targetX = comp.startX + deltaWorldX;
                                float targetY = comp.startY + deltaWorldY;
                                comp.x = std::round(targetX / GRID_SIZE) * GRID_SIZE;
                                comp.y = std::round(targetY / GRID_SIZE) * GRID_SIZE;
                            }
                        }

                        rebuildAllWirePaths();
                    }

                    updateHoveredElements();
                }
            }

            if (e.type == SDL_MOUSEBUTTONDOWN) {
                if (e.button.button == SDL_BUTTON_LEFT) {
                    if (showProperties && currentState == AppState::WORKSPACE) {
                        SDL_Point point{mouseX, mouseY};
                        SDL_Rect labelBox{300, 190, 350, 36};
                        SDL_Rect valueBox{300, 260, 350, 36};
                        SDL_Rect okBox{300, 335, 160, 42};
                        SDL_Rect cancelBox{490, 335, 160, 42};

                        if (SDL_PointInRect(&point, &labelBox)) propertiesField = 0;
                        else if (SDL_PointInRect(&point, &valueBox)) propertiesField = 1;
                        else if (SDL_PointInRect(&point, &okBox)) applyProperties();
                        else if (SDL_PointInRect(&point, &cancelBox)) closeProperties();
                        continue;
                    }

                    if (currentState == AppState::MAIN_MENU) {
                        if (btnNewProject->isClicked(mouseX, mouseY)) currentState = AppState::NEW_PROJECT_DIALOG;
                    }
                    else if (currentState == AppState::NEW_PROJECT_DIALOG) {
                        if (btnA4->isClicked(mouseX, mouseY) || btnA3->isClicked(mouseX, mouseY) || btnCustom->isClicked(mouseX, mouseY)) {
                            currentState = AppState::WORKSPACE;
                        }
                    }
                    else if (currentState == AppState::WORKSPACE) {
                        // Interactive components from Part 6
                        if (mouseX > SIDEBAR_WIDTH) {
                            for (auto it = canvasComponents.rbegin(); it != canvasComponents.rend(); ++it) {
                                if (it->contains(worldX, worldY)) {
                                    if (it->type == "SWITCH") {
                                        saveUndoState();
                                        it->switchOn = !it->switchOn;
                                        it->value = it->switchOn ? "ON" : "OFF";
                                        addSimulationLog(it->name + (it->switchOn ? " -> ON" : " -> OFF"));
                                        it->isSelected = true;
                                        break;
                                    }
                                    if (it->type == "BUTTON") {
                                        it->buttonPressed = true;
                                        it->isSelected = true;
                                        addSimulationLog(it->name + " pressed.");
                                        break;
                                    }
                                }
                            }
                        }

                        if (btnRun->isClicked(mouseX, mouseY)) {
                            setSimulationMode(SimulationMode::RUNNING);
                        }
                        else if (btnPause->isClicked(mouseX, mouseY)) {
                            setSimulationMode(SimulationMode::PAUSED);
                        }
                        else if (btnStop->isClicked(mouseX, mouseY)) {
                            setSimulationMode(SimulationMode::STOPPED);
                        }
                        else if (btnBackToMenu->isClicked(mouseX, mouseY)) {
                            cancelWiring();
                            currentState = AppState::MAIN_MENU;
                        }
                        else if (btnPickDevices->isClicked(mouseX, mouseY)) {
                            currentState = AppState::PICK_DEVICES_DIALOG;
                            SDL_StartTextInput();
                        }
                            // کلیک در پنل سمت چپ -> لینک شدن به مرحله بعد
                        else if (mouseX < SIDEBAR_WIDTH && mouseY > 40 && mouseY < 570) {
                            int idx = (mouseY - 50) / 30;
                            if (idx >= 0 && idx < (int)activeDevices.size()) {
                                selectedActiveIndex = idx;
                                deviceToPlace = activeDevices[idx].id; // قطعه آماده‌ی جای‌گذاری می‌شود
                                for (auto& c : canvasComponents) c.isSelected = false; // دی‌سلکت بقیه
                            }
                        }
                            // کلیک روی بوم طراحی اصلی
                        else if (mouseX > SIDEBAR_WIDTH) {
                            bool isDoubleClick = (SDL_GetTicks() - lastClickTime < 300);
                            lastClickTime = SDL_GetTicks();

                            // 1. قرار دادن قطعه جدید روی صفحه (آیتم 1.4)
                            if (!deviceToPlace.empty()) {
                                saveUndoState();
                                std::string autoName = deviceToPlace.substr(0, 1) + std::to_string(componentCounter++);
                                canvasComponents.push_back(CircuitComponent(deviceToPlace, snappedWorldX, snappedWorldY, autoName));
                                deviceToPlace = ""; // ریست کردن بعد از چیدن
                                selectedActiveIndex = -1;
                            }
                            else {
                                // شروع یا پایان سیم‌کشی با کلیک روی پایه‌ها
                                if (!isDoubleClick) {
                                    int clickedPinComponent = -1;
                                    int clickedPinIndex = -1;

                                    if (findPinAt(worldX, worldY,
                                                  clickedPinComponent,
                                                  clickedPinIndex)) {

                                        if (!isWiring) {
                                            isWiring = true;
                                            wireStartComponent = clickedPinComponent;
                                            wireStartPin = clickedPinIndex;

                                            std::cout
                                                    << "Wire started from component "
                                                    << wireStartComponent
                                                    << ", pin "
                                                    << wireStartPin
                                                    << std::endl;
                                        } else {
                                            if (clickedPinComponent == wireStartComponent &&
                                                clickedPinIndex == wireStartPin) {
                                                cancelWiring();
                                            } else if (!wireAlreadyExists(
                                                    wireStartComponent,
                                                    wireStartPin,
                                                    clickedPinComponent,
                                                    clickedPinIndex)) {

                                                saveUndoState();
                                                wires.emplace_back(
                                                        wireStartComponent,
                                                        wireStartPin,
                                                        clickedPinComponent,
                                                        clickedPinIndex);

                                                rebuildWirePath(wires.back());
                                                cancelWiring();

                                                std::cout
                                                        << "Wire created successfully."
                                                        << std::endl;
                                            } else {
                                                std::cout
                                                        << "This wire already exists."
                                                        << std::endl;
                                                cancelWiring();
                                            }
                                        }

                                        break;
                                    }

                                    // اگر روی سیم کلیک شود، Delete آن را حذف خواهد کرد.
                                    if (hoveredWireIndex != -1) {
                                        std::cout
                                                << "Wire selected. Press Delete to remove it."
                                                << std::endl;
                                        break;
                                    }
                                }

                                // بررسی کلیک روی قطعات موجود
                                bool clickedOnComponent = false;
                                for (auto it = canvasComponents.rbegin(); it != canvasComponents.rend(); ++it) {
                                    if (it->contains(worldX, worldY)) {
                                        clickedOnComponent = true;

                                        // پنجره ویژگی‌ها با دابل کلیک (آیتم 7.4)
                                        if (isDoubleClick) {
                                            int targetIndex = static_cast<int>(&(*it) - canvasComponents.data());
                                            openProperties(targetIndex);
                                            break;
                                        }

                                        const Uint8* state = SDL_GetKeyboardState(NULL);
                                        if (!state[SDL_SCANCODE_LSHIFT] && !it->isSelected) {
                                            for (auto& c : canvasComponents) c.isSelected = false;
                                        }
                                        it->isSelected = true;

                                        // شروع Drag
                                        isDragging = true;
                                        dragStartWorldX = worldX;
                                        dragStartWorldY = worldY;
                                        for (auto& c : canvasComponents) {
                                            if (c.isSelected) {
                                                c.startX = c.x;
                                                c.startY = c.y;
                                            }
                                        }
                                        break;
                                    }
                                }

                                // 3. شروع انتخاب چندگانه با کشیدن موس (آیتم 2.2.4)
                                if (!clickedOnComponent) {
                                    isSelecting = true;
                                    selectStartX = worldX;
                                    selectStartY = worldY;

                                    const Uint8* state = SDL_GetKeyboardState(NULL);
                                    if (!state[SDL_SCANCODE_LSHIFT]) {
                                        for (auto& c : canvasComponents) c.isSelected = false;
                                    }
                                }
                            }
                        }
                    }
                    else if (currentState == AppState::PICK_DEVICES_DIALOG) {
                        if (btnCloseDialog->isClicked(mouseX, mouseY)) {
                            currentState = AppState::WORKSPACE;
                            SDL_StopTextInput();
                        }
                        if (mouseX >= 110 && mouseX <= 230) {
                            std::vector<std::string> cats = {"All", "Analog", "Digital", "Power Sources", "Interactive", "Optoelectronics"};
                            int startY = 160;
                            for (size_t i = 0; i < cats.size(); ++i) {
                                if (mouseY >= startY + (int)i * 30 && mouseY <= startY + (int)i * 30 + 25) {
                                    selectedCategory = cats[i];
                                    selectedLibraryIndex = -1;
                                }
                            }
                        }
                        auto filtered = getFilteredLibrary();
                        if (mouseX >= 250 && mouseX <= 500 && mouseY >= 160 && mouseY <= 470) {
                            int idx = (mouseY - 160) / 30;
                            if (idx >= 0 && idx < (int)filtered.size()) selectedLibraryIndex = idx;
                        }
                        if (btnAddSelected->isClicked(mouseX, mouseY) && selectedLibraryIndex != -1 && selectedLibraryIndex < (int)filtered.size()) {
                            activeDevices.push_back(filtered[selectedLibraryIndex]);
                            currentState = AppState::WORKSPACE;
                            SDL_StopTextInput();
                        }
                    }
                }
                else if (e.button.button == SDL_BUTTON_RIGHT) {
                    if (currentState == AppState::WORKSPACE) {
                        if (mouseX > SIDEBAR_WIDTH) {
                            isPanning = true; panStartX = mouseX; panStartY = mouseY;
                            camStartX = cameraX; camStartY = cameraY;
                        } else {
                            int idx = (mouseY - 50) / 30;
                            if (idx >= 0 && idx < (int)activeDevices.size()) {
                                activeDevices.erase(activeDevices.begin() + idx);
                                if (selectedActiveIndex >= (int)activeDevices.size()) selectedActiveIndex = -1;
                                deviceToPlace = ""; // ریست کردن جای‌گذاری در صورت حذف از لیست
                            }
                        }
                    }
                }
            }
