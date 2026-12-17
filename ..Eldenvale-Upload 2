CXX = g++
CXXFLAGS = -std=c++20 -O3 -MMD -MP -Wall -Wextra -Wno-unused-parameter -flto -Isrc
LDFLAGS = -O3 -flto -s -static -mwindows -lopengl32 -lgdi32 -luser32 -lwinmm -lpsapi

SRCS = \
	src/main.cpp \
	src/render/gl_loader.cpp \
	src/render/textures.cpp \
	src/render/renderer.cpp \
	src/audio/sound.cpp \
	src/world/chunk.cpp \
	src/world/world_gen.cpp \
	src/world/world.cpp \
	src/rpg/items.cpp \
	src/rpg/quests.cpp \
	src/rpg/entities.cpp \
	src/game/ui.cpp \
	src/game/game.cpp

OBJS = $(SRCS:.cpp=.o)
DEPS = $(SRCS:.cpp=.d)
TARGET = Eldenvale.exe

all: $(TARGET)

$(TARGET): $(OBJS)
	$(CXX) $(OBJS) -o $(TARGET) $(LDFLAGS)

%.o: %.cpp
	$(CXX) $(CXXFLAGS) -c $< -o $@

-include $(DEPS)

clean:
	del /Q $(subst /,\,$(OBJS) $(DEPS)) $(TARGET) 2>nul || exit 0
