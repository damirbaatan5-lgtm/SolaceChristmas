from pathlib import Path
import json

def write(path, content):
    file = Path(path)
    file.parent.mkdir(parents=True, exist_ok=True)
    file.write_text(content.strip() + "\n", encoding="utf-8")

resources = "src/main/resources/"
java = "src/main/java/ru/solacecraft/solacechristmas/"

write("pom.xml", """
<project xmlns="http://maven.apache.org/POM/4.0.0"
 xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
 xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
 https://maven.apache.org/xsd/maven-4.0.0.xsd">
 <modelVersion>4.0.0</modelVersion>
 <groupId>ru.solacecraft</groupId>
 <artifactId>SolaceChristmas</artifactId>
 <version>0.2.0</version>

 <properties>
  <maven.compiler.release>21</maven.compiler.release>
  <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
 </properties>

 <repositories>
  <repository>
   <id>papermc</id>
   <url>https://repo.papermc.io/repository/maven-public/</url>
  </repository>
 </repositories>

 <dependencies>
  <dependency>
   <groupId>io.papermc.paper</groupId>
   <artifactId>paper-api</artifactId>
   <version>1.21.11-R0.1-SNAPSHOT</version>
   <scope>provided</scope>
  </dependency>

  <dependency>
   <groupId>org.xerial</groupId>
   <artifactId>sqlite-jdbc</artifactId>
   <version>3.49.1.0</version>
   <exclusions>
    <exclusion>
     <groupId>org.slf4j</groupId>
     <artifactId>slf4j-api</artifactId>
    </exclusion>
   </exclusions>
  </dependency>
 </dependencies>

 <build>
  <finalName>SolaceChristmas</finalName>
  <plugins>
   <plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
    <version>3.13.0</version>
    <configuration>
     <release>21</release>
    </configuration>
   </plugin>

   <plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-shade-plugin</artifactId>
    <version>3.6.0</version>
    <executions>
     <execution>
      <phase>package</phase>
      <goals><goal>shade</goal></goals>
      <configuration>
       <createDependencyReducedPom>false</createDependencyReducedPom>
       <filters>
        <filter>
         <artifact>*:*</artifact>
         <excludes>
          <exclude>META-INF/*.SF</exclude>
          <exclude>META-INF/*.RSA</exclude>
          <exclude>META-INF/*.DSA</exclude>
         </excludes>
        </filter>
       </filters>
      </configuration>
     </execution>
    </executions>
   </plugin>
  </plugins>
 </build>
</project>
""")

write(resources + "plugin.yml", """
name: SolaceChristmas
version: '0.2.0'
main: ru.solacecraft.solacechristmas.SolaceChristmas
api-version: '1.21'
description: Новогоднее событие SolaceCraft
authors: [SolaceCraft]

commands:
  newyear:
    description: Управление новогодним событием
    usage: /newyear

permissions:
  newyear.admin:
    default: op
""")

write(resources + "config.yml", """
# SolaceCraft — новогоднее событие
server-name: SolaceCraft
timezone: Europe/Moscow
date: '2026-12-25T18:00:00'

npc:
  configured: false
  name: 'Дед Мороз'
  world: world
  x: 0.5
  y: 100
  z: 0.5
  yaw: 0
  pitch: 0

gui:
  refresh-ticks: 10
  cooldown-ms: 350
""")

materials = """
SPRUCE_LOG|Еловое бревно|20000
SPRUCE_PLANKS|Еловые доски|12000
SPRUCE_LEAVES|Еловая листва|0
SPRUCE_STAIRS|Еловые ступеньки|3500
SPRUCE_SLAB|Еловая плита|4000
BIRCH_LOG|Берёзовое бревно|2500
BIRCH_PLANKS|Берёзовые доски|3000
OAK_LOG|Дубовое бревно|3000
OAK_PLANKS|Дубовые доски|3500
MOSS_BLOCK|Блок мха|4000
AZALEA|Азалия|700
FLOWERING_AZALEA|Цветущая азалия|500
DEAD_BUSH|Сухой куст|250
OAK_LEAVES|Дубовая листва|4500
BIRCH_LEAVES|Берёзовая листва|3500
AZALEA_LEAVES|Листва азалии|2000
PINK_WOOL|Розовая шерсть|10000
LIGHT_BLUE_WOOL|Голубая шерсть|8500
BLUE_WOOL|Синяя шерсть|4000
WHITE_WOOL|Белая шерсть|6000
RED_WOOL|Красная шерсть|3500
PINK_CONCRETE|Розовый бетон|4000
LIGHT_BLUE_CONCRETE|Голубой бетон|4000
BLUE_CONCRETE|Синий бетон|2500
WHITE_CONCRETE|Белый бетон|3000
PINK_TERRACOTTA|Розовая терракота|2200
LIGHT_BLUE_GLAZED_TERRACOTTA|Голубая глазурованная керамика|2000
BLUE_GLAZED_TERRACOTTA|Синяя глазурованная керамика|1600
MAGENTA_WOOL|Пурпурная шерсть|1400
CYAN_WOOL|Бирюзовая шерсть|1400
PURPLE_WOOL|Фиолетовая шерсть|1200
YELLOW_WOOL|Жёлтая шерсть|1800
SEA_LANTERN|Морской фонарь|1200
GLOWSTONE|Светокамень|1600
REDSTONE_LAMP|Редстоуновая лампа|600
SEA_PICKLE|Морской огурец|500
GLASS|Стекло|5000
PINK_STAINED_GLASS|Розовое стекло|2500
LIGHT_BLUE_STAINED_GLASS|Голубое стекло|2500
BLUE_STAINED_GLASS|Синее стекло|1500
GLASS_PANE|Стеклянная панель|1500
LANTERN|Фонарь|800
SOUL_LANTERN|Фонарь душ|500
CANDLE|Свеча|600
PINK_CANDLE|Розовая свеча|400
LIGHT_BLUE_CANDLE|Голубая свеча|400
STONE_BRICKS|Каменные кирпичи|5000
POLISHED_ANDESITE|Полированный андезит|3000
POLISHED_DIORITE|Полированный диорит|3000
QUARTZ_BLOCK|Кварцевый блок|2200
SMOOTH_QUARTZ|Гладкий кварц|1800
PURPUR_BLOCK|Пурпурный блок|800
PRISMARINE|Призмарин|1600
DARK_PRISMARINE|Тёмный призмарин|1000
CALCITE|Кальцит|1300
AMETHYST_BLOCK|Аметистовый блок|600
SNOW|Снег|3500
SNOW_BLOCK|Снежный блок|6500
ICE|Лёд|2500
PACKED_ICE|Плотный лёд|1600
BLUE_ICE|Синий лёд|250
POPPY|Мак|500
DANDELION|Одуванчик|500
BLUE_ORCHID|Синяя орхидея|300
PINK_TULIP|Розовый тюльпан|350
WHITE_TULIP|Белый тюльпан|350
LILY_OF_THE_VALLEY|Ландыш|250
FERN|Папоротник|400
PINK_CARPET|Розовый ковёр|1200
LIGHT_BLUE_CARPET|Голубой ковёр|1200
WHITE_CARPET|Белый ковёр|1500
PINK_BANNER|Розовый флаг|150
LIGHT_BLUE_BANNER|Голубой флаг|150
DIAMOND_BLOCK|Алмазный блок|24
GOLD_BLOCK|Золотой блок|100
EMERALD_BLOCK|Изумрудный блок|48
NETHERITE_BLOCK|Незеритовый блок|2
"""

rows = [
    line.split("|")
    for line in materials.strip().splitlines()
]

assert len(rows) == 77
assert len(set(row[0] for row in rows)) == 77

remaining = 212648 - sum(int(r[2]) for r in rows)

assert remaining > 0

rows[2][2] = str(remaining)

assert sum(int(r[2]) for r in rows) == 212648

yaml = ["# SolaceCraft — 77 материалов", "materials:"]

for index, (material, name, amount) in enumerate(rows):
    yaml.extend([
        f"  {material}:",
        "    name: " + json.dumps(name, ensure_ascii=False),
        f"    required: {amount}",
        f"    position: {index}"
    ])

write(resources + "materials.yml", "\n".join(yaml))

write(java + "Storage.java", r"""
package ru.solacecraft.solacechristmas;

import java.sql.*;
import java.util.*;
import java.util.concurrent.*;

final class Storage {

    private final ExecutorService worker =
        Executors.newSingleThreadExecutor();

    private Connection db;

    interface Work<T> {
        T run() throws Exception;
    }

    <T> CompletableFuture<T> submit(Work<T> work) {
        return CompletableFuture.supplyAsync(() -> {
            try {
                return work.run();
            } catch (Exception e) {
                throw new CompletionException(e);
            }
        }, worker);
    }

    record Data(
        String state,
        Map<String,Integer> totals,
        Map<UUID,Map<String,Integer>> personal,
        int pending
    ) {}

    CompletableFuture<Data> load(String file) {
        return submit(() -> {

            Class.forName("org.sqlite.JDBC");
            db = DriverManager.getConnection("jdbc:sqlite:" + file);

            try (Statement s = db.createStatement()) {
                s.execute("PRAGMA journal_mode=WAL");
                s.execute("PRAGMA synchronous=FULL");
                s.execute("PRAGMA busy_timeout=5000");

                s.executeUpdate("""
                    CREATE TABLE IF NOT EXISTS event(
                        id INTEGER PRIMARY KEY,
                        state TEXT NOT NULL
                    )
                    """);

                s.executeUpdate("""
                    INSERT OR IGNORE INTO event(id,state)
                    VALUES(1,'INACTIVE')
                    """);

                s.executeUpdate("""
                    CREATE TABLE IF NOT EXISTS donations(
                        id TEXT PRIMARY KEY,
                        player TEXT NOT NULL,
                        material TEXT NOT NULL,
                        amount INTEGER NOT NULL CHECK(amount>0),
                        status TEXT NOT NULL,
                        created INTEGER NOT NULL
                    )
                    """);

                s.executeUpdate("""
                    CREATE INDEX IF NOT EXISTS donation_lookup
                    ON donations(status,player,material)
                    """);
            }

            String state;

            try (Statement s = db.createStatement();
                 ResultSet r = s.executeQuery(
                     "SELECT state FROM event WHERE id=1")) {
                r.next();
                state = r.getString(1);
            }

            Map<String,Integer> totals = new HashMap<>();
            Map<UUID,Map<String,Integer>> personal = new HashMap<>();

            try (Statement s = db.createStatement();
                 ResultSet r = s.executeQuery("""
                    SELECT player,material,SUM(amount)
                    FROM donations
                    WHERE status='DONE'
                    GROUP BY player,material
                    """)) {

                while (r.next()) {
                    UUID id = UUID.fromString(r.getString(1));
                    String material = r.getString(2);
                    int amount = r.getInt(3);

                    totals.merge(material,amount,Integer::sum);

                    personal.computeIfAbsent(
                        id,k -> new HashMap<>()
                    ).put(material,amount);
                }
            }

            int pending;

            try (Statement s = db.createStatement();
                 ResultSet r = s.executeQuery(
                     "SELECT COUNT(*) FROM donations WHERE status='PENDING'"
                 )) {

                r.next();
                pending = r.getInt(1);
            }

            return new Data(state,totals,personal,pending);
        });
    }

    CompletableFuture<Void> state(String state) {
        return submit(() -> {
            try (PreparedStatement s = db.prepareStatement(
                "UPDATE event SET state=? WHERE id=1"
            )) {
                s.setString(1,state);
                s.executeUpdate();
            }
            return null;
        });
    }

    CompletableFuture<Void> reserve(
        UUID id, UUID player, String material, int amount
    ) {
        return submit(() -> {

            try (PreparedStatement s = db.prepareStatement("""
                INSERT INTO donations
                (id,player,material,amount,status,created)
                VALUES(?,?,?,?,'PENDING',?)
                """)) {

                s.setString(1,id.toString());
                s.setString(2,player.toString());
                s.setString(3,material);
                s.setInt(4,amount);
                s.setLong(5,System.currentTimeMillis());
                s.executeUpdate();
            }

            return null;
        });
    }

    CompletableFuture<Void> finish(UUID id, boolean success) {
        return submit(() -> {

            try (PreparedStatement s = db.prepareStatement("""
                UPDATE donations SET status=?
                WHERE id=? AND status='PENDING'
                """)) {

                s.setString(1,success ? "DONE" : "CANCELLED");
                s.setString(2,id.toString());

                if (s.executeUpdate()!=1) {
                    throw new SQLException("Операция уже обработана");
                }
            }

            return null;
        });
    }

    void close() {
        worker.shutdown();

        try {
            if (worker.awaitTermination(30,TimeUnit.SECONDS)
                && db != null) {
                db.close();
            }
        } catch (Exception e) {
            throw new IllegalStateException(e);
        }
    }
}
""")

write(java + "SolaceChristmas.java", r"""
package ru.solacecraft.solacechristmas;

import net.kyori.adventure.text.Component;
import net.kyori.adventure.text.minimessage.MiniMessage;

import org.bukkit.*;
import org.bukkit.command.*;
import org.bukkit.configuration.file.YamlConfiguration;
import org.bukkit.entity.*;
import org.bukkit.event.*;
import org.bukkit.event.entity.EntityDamageEvent;
import org.bukkit.event.inventory.*;
import org.bukkit.event.player.*;
import org.bukkit.inventory.*;
import org.bukkit.plugin.java.JavaPlugin;

import java.io.File;
import java.time.*;
import java.util.*;
import java.util.logging.Level;

public final class SolaceChristmas extends JavaPlugin
        implements Listener {

    private static final MiniMessage MM =
        MiniMessage.miniMessage();

    private static final String PREFIX =
        "<gradient:#F08FDF:#7ABDFF><bold>SolaceCraft</bold>"
        + "</gradient> <dark_gray>»</dark_gray> <white>";

    private static final int[] SLOTS = {
        10,11,12,13,14,15,16,
        19,20,21,22,23,24,25,
        28,29,30,31,32,33,34,
        37,38,39,40,41,42,43
    };

    private record Resource(Material type,String name,int goal) {}

    private final List<Resource> resources = new ArrayList<>();

    private final Map<String,Integer> totals = new HashMap<>();
    private final Map<String,Integer> reserved = new HashMap<>();

    private final Map<UUID,Map<String,Integer>> personal =
        new HashMap<>();

    private final Set<UUID> busy = new HashSet<>();
    private final Map<UUID,Long> cooldown = new HashMap<>();

    private final Map<UUID,Menu> viewers = new HashMap<>();

    private final Storage storage = new Storage();

    private Villager santa;
    private Chunk npcChunk;

    private String state = "INACTIVE";

    private boolean ready;
    private boolean dirty;
    private boolean changing;
    private boolean blocked;

    private long target;

    private static final class Menu implements InventoryHolder {

        final int page;
        final Resource resource;
        Inventory inventory;

        Menu(int page, Resource resource) {
            this.page = page;
            this.resource = resource;
        }

        public Inventory getInventory() {
            return inventory;
        }
    }

    private Component text(String value) {
        return MM.deserialize(value);
    }

    private void tell(CommandSender sender,String value) {
        sender.sendMessage(text(PREFIX + value));
    }

    private void mainThread(Runnable action) {
        if (isEnabled()) {
            Bukkit.getScheduler().runTask(this,action);
        }
    }

    @Override
    public void onEnable() {
        try {
            saveDefaultConfig();

            File file = new File(getDataFolder(),"materials.yml");

            if (!file.exists()) {
                saveResource("materials.yml",false);
            }

            YamlConfiguration yaml = new YamlConfiguration();
            yaml.load(file);

            var root = Objects.requireNonNull(
                yaml.getConfigurationSection("materials")
            );

            for (String key : root.getKeys(false)) {
                Material type = Material.valueOf(key);
                int goal = root.getInt(key + ".required");
                String name = root.getString(key + ".name",key);

                if (goal <= 0 || !type.isItem()) {
                    throw new IllegalArgumentException(key);
                }

                resources.add(new Resource(type,name,goal));
            }

            if (resources.size()!=77 ||
                resources.stream().mapToLong(Resource::goal).sum()!=212648) {
                throw new IllegalArgumentException(
                    "Ошибка количества материалов"
                );
            }

            target = LocalDateTime.parse(
                getConfig().getString("date","2026-12-25T18:00:00")
            ).atZone(ZoneId.of(
                getConfig().getString("timezone","Europe/Moscow")
            )).toInstant().toEpochMilli();

            Bukkit.getPluginManager().registerEvents(this,this);

            storage.load(
                new File(getDataFolder(),"christmas.db").getAbsolutePath()
            ).whenComplete((data,error) -> mainThread(() -> {

                if (error!=null) {
                    getLogger().log(Level.SEVERE,"Ошибка SQLite",error);
                    Bukkit.getPluginManager().disablePlugin(this);
                    return;
                }

                state = data.state();
                totals.putAll(data.totals());
                personal.putAll(data.personal());

                blocked = data.pending()>0;

                if (blocked) {
                    getLogger().severe(
                        "Сбор заблокирован. Незавершённых операций: "
                        + data.pending()
                        + ". Требуется сверка donations в SQLite."
                    );
                }

                for (Resource resource : resources) {
                    if (count(resource)>resource.goal()) {
                        getLogger().severe(
                            "Прогресс превышает цель " + resource.type()
                        );
                        blocked=true;
                    }
                }

                ready=true;

                if (!state.equals("INACTIVE")) {
                    spawnNpc();
                }

                checkCompleted();

                getLogger().info(
                    "SolaceChristmas 0.2.0 | " + state
                    + " | 77 материалов"
                );
            }));

            Bukkit.getScheduler().runTaskTimer(this,() -> {
                if (!dirty) return;

                dirty=false;

                for (var entry : List.copyOf(viewers.entrySet())) {
                    Player player=Bukkit.getPlayer(entry.getKey());

                    if (player!=null) {
                        render(player,entry.getValue());
                    }
                }
            },10L,Math.max(5L,
                getConfig().getLong("gui.refresh-ticks",10L)
            ));

            Bukkit.getScheduler().runTaskTimer(this,() -> {
                if (ready && state.equals("WAITING")) {
                    Bukkit.broadcast(text(
                        PREFIX+"<aqua>"+remaining()
                    ));
                }
            },1200L,36000L);

        } catch (Exception e) {
            getLogger().log(Level.SEVERE,"Ошибка запуска",e);
            Bukkit.getPluginManager().disablePlugin(this);
        }
    }

    private void removeNpc() {
        if (santa!=null) {
            santa.remove();
            santa=null;
        }

        if (npcChunk!=null) {
            npcChunk.removePluginChunkTicket(this);
            npcChunk=null;
        }
    }

    private Location npcLocation() {
        if (!getConfig().getBoolean("npc.configured")) return null;

        World world=Bukkit.getWorld(
            getConfig().getString("npc.world","world")
        );

        if (world==null) return null;

        return new Location(
            world,
            getConfig().getDouble("npc.x"),
            getConfig().getDouble("npc.y"),
            getConfig().getDouble("npc.z"),
            (float)getConfig().getDouble("npc.yaw"),
            (float)getConfig().getDouble("npc.pitch")
        );
    }

    private void spawnNpc() {
        removeNpc();

        Location location=npcLocation();

        if (location==null) {
            getLogger().warning("Не задана доступная точка Деда Мороза");
            return;
        }

        npcChunk=location.getChunk();
        npcChunk.addPluginChunkTicket(this);

        santa=location.getWorld().spawn(location,Villager.class,v -> {
            v.setAI(false);
            v.setAdult();
            v.setInvulnerable(true);
            v.setSilent(true);
            v.setCollidable(false);
            v.setPersistent(false);
            v.setGravity(false);
            v.setCanPickupItems(false);
            v.customName(text(
                "<gradient:#F08FDF:#7ABDFF>✦ "
                +getConfig().getString("npc.name","Дед Мороз")
                +" ✦</gradient>"
            ));
            v.setCustomNameVisible(true);
        });
    }

    @EventHandler
    public void interact(PlayerInteractEntityEvent event) {
        if (santa==null || !event.getRightClicked().equals(santa)) {
            return;
        }

        event.setCancelled(true);

        if (event.getHand()!=EquipmentSlot.HAND) return;

        if (state.equals("WAITING")) {
            tell(event.getPlayer(),remaining());
        } else if (ready && state.equals("COLLECTING")) {
            open(event.getPlayer(),0,null);
        }
    }

    @EventHandler
    public void damage(EntityDamageEvent event) {
        if (santa!=null && event.getEntity().equals(santa)) {
            event.setCancelled(true);
        }
    }

    private int count(Resource resource) {
        return totals.getOrDefault(resource.type().name(),0);
    }

    private int total() {
        return totals.values().stream().mapToInt(i->i).sum();
    }

    private String remaining() {
        long seconds=(target-System.currentTimeMillis())/1000;

        if (seconds<=0) {
            return "Наступило время строительства ёлки.";
        }

        return "До строительства осталось "
            + seconds/86400+" д. "
            + seconds/3600%24+" ч. "
            + seconds/60%60+" мин.";
    }

    private String bar(int value,int max) {
        int filled=Math.clamp((long)value*20/max,0,20);

        return "<gradient:#F08FDF:#7ABDFF>"
            +"▰".repeat(filled)
            +"</gradient><dark_gray>"
            +"▰".repeat(20-filled);
    }

    private ItemStack icon(Material type,String name,String... lore) {
        ItemStack item=new ItemStack(type);

        item.editMeta(meta->{
            meta.displayName(text(name));
            meta.lore(Arrays.stream(lore).map(this::text).toList());
        });

        return item;
    }

    private void open(Player player,int page,Resource resource) {
        if (page<0 || page>2) return;

        Menu menu=new Menu(page,resource);

        menu.inventory=Bukkit.createInventory(
            menu,resource==null ? 54 : 27,
            text("<gradient:#F08FDF:#7ABDFF>✦ "
                +(resource==null
                    ? "Ёлка SolaceCraft "+(page+1)+"/3"
                    : "Сдача ресурсов")
                +"</gradient>")
        );

        for (int i=0;i<menu.inventory.getSize();i++) {
            menu.inventory.setItem(i,icon(
                i%2==0
                    ? Material.PINK_STAINED_GLASS_PANE
                    : Material.LIGHT_BLUE_STAINED_GLASS_PANE,
                " "
            ));
        }

        render(player,menu);
        player.openInventory(menu.inventory);

        if (resource==null) {
            viewers.put(player.getUniqueId(),menu);
        }

        player.playSound(
            player.getLocation(),"block.amethyst_block.chime",0.5f,1.5f
        );
    }

    private void render(Player player,Menu menu) {
        Inventory inv=menu.inventory;

        if (menu.resource!=null) {
            inv.setItem(4,icon(menu.resource.type(),
                "<#FFB9EB>"+menu.resource.name()));

            inv.setItem(10,icon(Material.LIME_DYE,"<green>Сдать 1"));
            inv.setItem(12,icon(Material.LIGHT_BLUE_DYE,"<aqua>Сдать 16"));
            inv.setItem(14,icon(Material.PINK_DYE,"<#F08FDF>Сдать 64"));
            inv.setItem(16,icon(Material.HOPPER,"<gold>Сдать всё"));
            inv.setItem(22,icon(Material.ARROW,"<white>Назад"));
            return;
        }

        inv.setItem(4,icon(Material.NETHER_STAR,
            "<#FFB9EB>✦ Новогоднее чудо",
            "<white>Построим ёлку всем сервером!",
            "<gray>SolaceCraft • Зима 2026"));

        for (int i=0;i<SLOTS.length;i++) {
            int index=menu.page*28+i;
            if (index>=resources.size()) break;

            Resource r=resources.get(index);
            int amount=count(r);

            int own=personal.getOrDefault(
                player.getUniqueId(),Map.of()
            ).getOrDefault(r.type().name(),0);

            inv.setItem(SLOTS[i],icon(
                r.type(),"<#FFB9EB>✦ "+r.name(),
                "",
                "<white>Собрано <#7ABDFF>"+amount+" / "+r.goal(),
                "<white>Осталось <#F08FDF>"+(r.goal()-amount),
                "<white>Ваш вклад <aqua>"+own,
                "",
                bar(amount,r.goal()),
                "",
                amount>=r.goal()
                    ? "<green>✔ Собрано"
                    : "<yellow>Нажмите для сдачи"
            ));
        }

        if (menu.page>0) {
            inv.setItem(46,icon(Material.ARROW,"<aqua>← Назад"));
        }

        if (menu.page<2) {
            inv.setItem(52,icon(Material.ARROW,"<#F08FDF>Вперёд →"));
        }

        inv.setItem(49,icon(Material.END_CRYSTAL,
            "<#FFB9EB>Общий прогресс",
            "<white>"+total()+" / 212 648",
            bar(total(),212648)));

        inv.setItem(53,icon(Material.BARRIER,"<red>Закрыть"));
    }

    @EventHandler
    public void click(InventoryClickEvent event) {
        Inventory inv=event.getView().getTopInventory();

        if (!(inv.getHolder() instanceof Menu menu)) return;

        event.setCancelled(true);

        if (!(event.getWhoClicked() instanceof Player player)
            || event.getClickedInventory()!=inv
            || event.getClick()!=ClickType.LEFT) return;

        int slot=event.getRawSlot();

        mainThread(()->{
            if (!player.isOnline()
                || player.getOpenInventory().getTopInventory()!=inv) return;

            if (menu.resource!=null) {
                if (slot==22) {
                    open(player,menu.page,null);
                    return;
                }

                int amount=switch(slot) {
                    case 10 -> 1;
                    case 12 -> 16;
                    case 14 -> 64;
                    case 16 -> Integer.MAX_VALUE;
                    default -> 0;
                };

                if (amount>0) donate(player,menu,amount);
                return;
            }

            if (slot==53) {
                player.closeInventory();
                return;
            }

            if (slot==46) open(player,menu.page-1,null);
            if (slot==52) open(player,menu.page+1,null);

            for (int i=0;i<SLOTS.length;i++) {
                int index=menu.page*28+i;

                if (slot==SLOTS[i] && index<resources.size()) {
                    open(player,menu.page,resources.get(index));
                    return;
                }
            }
        });
    }

    @EventHandler
    public void drag(InventoryDragEvent event) {
        if (event.getView().getTopInventory().getHolder()
            instanceof Menu) {
            event.setCancelled(true);
        }
    }

    @EventHandler
    public void close(InventoryCloseEvent event) {
        if (event.getInventory().getHolder() instanceof Menu menu) {
            viewers.remove(event.getPlayer().getUniqueId(),menu);
        }
    }

    @EventHandler
    public void quit(PlayerQuitEvent event) {
        UUID id=event.getPlayer().getUniqueId();
        viewers.remove(id);
        cooldown.remove(id);
    }

    private void donate(Player player,Menu menu,int requested) {
        UUID uuid=player.getUniqueId();

        if (!state.equals("COLLECTING") || blocked || changing) {
            tell(player,"<red>Сбор временно недоступен.");
            return;
        }

        long now=System.currentTimeMillis();

        if (busy.contains(uuid)
            || cooldown.getOrDefault(uuid,0L)>now) return;

        Resource r=menu.resource;
        String key=r.type().name();

        int left=r.goal()-count(r)-reserved.getOrDefault(key,0);

        if (left<=0) {
            tell(player,"Этот материал уже собран или зарезервирован.");
            return;
        }

        ItemStack sample=new ItemStack(r.type());

        int available=Arrays.stream(
            player.getInventory().getStorageContents()
        ).filter(s->s!=null && s.isSimilar(sample))
         .mapToInt(ItemStack::getAmount).sum();

        int amount=Math.min(Math.min(left,available),requested);

        if (amount<=0) {
            tell(player,"<red>У вас нет подходящих предметов.");
            return;
        }

        UUID operation=UUID.randomUUID();

        busy.add(uuid);
        reserved.merge(key,amount,Integer::sum);
        cooldown.put(uuid,now+350);

        storage.reserve(operation,uuid,key,amount)
            .whenComplete((result,error)->mainThread(()->{

                if (error!=null) {
                    release(uuid,key,amount);
                    fail(error);
                    return;
                }

                boolean valid=player.isOnline()
                    && !blocked
                    && !changing
                    && state.equals("COLLECTING")
                    && player.getOpenInventory()
                        .getTopInventory()==menu.inventory;

                boolean removed=valid && take(player,sample,amount);

                storage.finish(operation,removed)
                    .whenComplete((done,problem)->mainThread(()->{

                        release(uuid,key,amount);

                        if (problem!=null) {
                            fail(problem);
                            getLogger().severe(
                                "Проверить операцию "+operation
                            );
                            return;
                        }

                        if (!removed) {
                            if (player.isOnline()) {
                                tell(player,"Сдача отменена.");
                            }
                            return;
                        }

                        totals.merge(key,amount,Integer::sum);

                        personal.computeIfAbsent(
                            uuid,k->new HashMap<>()
                        ).merge(key,amount,Integer::sum);

                        dirty=true;

                        if (player.isOnline()) {
                            tell(player,"<green>Передано "+amount
                                +" × <#FFB9EB>"+r.name());

                            player.playSound(player.getLocation(),
                                "entity.player.levelup",0.5f,1.8f);

                            if (player.getOpenInventory()
                                .getTopInventory()==menu.inventory) {
                                open(player,menu.page,null);
                            }
                        }

                        checkCompleted();
                    }));
            }));
    }

    private boolean take(Player player,ItemStack sample,int amount) {
        ItemStack[] items=player.getInventory().getStorageContents();

        for (int i=0;i<items.length;i++) {
            if (items[i]!=null) items[i]=items[i].clone();
        }

        for (int i=0;i<items.length && amount>0;i++) {
            ItemStack item=items[i];

            if (item==null || !item.isSimilar(sample)) continue;

            int take=Math.min(amount,item.getAmount());
            amount-=take;

            if (take==item.getAmount()) items[i]=null;
            else item.setAmount(item.getAmount()-take);
        }

        if (amount!=0) return false;

        player.getInventory().setStorageContents(items);
        return true;
    }

    private void release(UUID id,String key,int amount) {
        busy.remove(id);
        reserved.merge(key,-amount,Integer::sum);
    }

    private void fail(Throwable error) {
        blocked=true;
        getLogger().log(Level.SEVERE,
            "Ошибка SQLite. Сбор остановлен до проверки.",error);
    }

    private void checkCompleted() {
        if (state.equals("COLLECTING") && !changing
            && total()==212648 && !blocked) {
            change("WAITING");
        }
    }

    private void change(String next) {
        if (changing) return;
        changing=true;

        storage.state(next).whenComplete((result,error)->mainThread(()->{
            changing=false;

            if (error!=null) {
                fail(error);
                return;
            }

            state=next;

            switch(next) {
                case "COLLECTING" -> {
                    spawnNpc();
                    Bukkit.broadcast(text(PREFIX+
                        "<#FFB9EB>Начался новогодний сбор ресурсов!"));
                    checkCompleted();
                }
                case "WAITING" -> Bukkit.broadcast(text(
                    PREFIX+"<green>Все 212 648 ресурсов собраны! "
                    +remaining()
                ));
                case "INACTIVE" -> {
                    removeNpc();
                    Bukkit.broadcast(text(PREFIX+"Сбор остановлен."));
                }
            }
        }));
    }

    @Override
    public boolean onCommand(CommandSender sender,Command command,
        String label,String[] args) {

        if (!ready) {
            tell(sender,"Данные загружаются.");
            return true;
        }

        if (!sender.hasPermission("newyear.admin")) {
            tell(sender,"<red>Недостаточно прав.");
            return true;
        }

        String sub=args.length==0 ? "status" : args[0].toLowerCase();

        switch(sub) {
            case "status" -> {
                tell(sender,"Состояние "+state);
                tell(sender,"Собрано "+total()+" / 212648");
                tell(sender,remaining());

                if (blocked) tell(sender,"<red>Требуется проверка SQLite.");
            }

            case "npc" -> {
                if (args.length==3
                    && args[1].equalsIgnoreCase("setspawn")
                    && args[2].equals("1")
                    && sender instanceof Player player) {

                    Location l=player.getLocation();

                    getConfig().set("npc.configured",true);
                    getConfig().set("npc.world",l.getWorld().getName());
                    getConfig().set("npc.x",l.getX());
                    getConfig().set("npc.y",l.getY());
                    getConfig().set("npc.z",l.getZ());
                    getConfig().set("npc.yaw",l.getYaw());
                    getConfig().set("npc.pitch",l.getPitch());

                    saveConfig();

                    if (!state.equals("INACTIVE")) spawnNpc();

                    tell(sender,"<green>Точка Деда Мороза сохранена.");
                } else {
                    tell(sender,"/newyear npc setspawn 1");
                }
            }

            case "start" -> {
                if (npcLocation()==null) {
                    tell(sender,"Сначала /newyear npc setspawn 1");
                } else if (blocked) {
                    tell(sender,"Проверьте базу данных.");
                } else if (state.equals("INACTIVE")) {
                    change("COLLECTING");
                } else {
                    tell(sender,"Событие уже запущено.");
                }
            }

            case "stop" -> {
                if (!busy.isEmpty()) {
                    tell(sender,"Дождитесь завершения сдачи ресурсов.");
                } else {
                    change("INACTIVE");
                }
            }

            case "gui" -> {
                if (sender instanceof Player p) open(p,0,null);
            }

            default -> tell(sender,
                "/newyear start, stop, status, gui, npc setspawn 1");
        }

        return true;
    }

    @Override
    public List<String> onTabComplete(CommandSender sender,
        Command command,String alias,String[] args) {

        if (!sender.hasPermission("newyear.admin")) return List.of();

        if (args.length==1) {
            return List.of("start","stop","status","gui","npc")
                .stream()
                .filter(s->s.startsWith(args[0].toLowerCase()))
                .toList();
        }

        if (args.length==2 && args[0].equalsIgnoreCase("npc")) {
            return List.of("setspawn");
        }

        if (args.length==3 && args[0].equalsIgnoreCase("npc")) {
            return List.of("1");
        }

        return List.of();
    }

    @Override
    public void onDisable() {
        ready=false;

        for (Player p:Bukkit.getOnlinePlayers()) {
            if (p.getOpenInventory().getTopInventory()
                .getHolder() instanceof Menu) {
                p.closeInventory();
            }
        }

        removeNpc();
        storage.close();
    }
}
""")

print("SolaceChristmas 0.2.0")
print("Созданы исходники Java и конфигурации.")
print("Материалов:", len(rows))
print("Общая цель:", sum(int(r[2]) for r in rows))
